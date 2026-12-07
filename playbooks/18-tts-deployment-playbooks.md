# TTS Deployment Playbooks

## Overview

The homelab runs a multi-tier text-to-speech stack across three node types: an **Alpine-based worker** (pi4-worker-01) for lightweight ONNX inference, an **Ubuntu compute node** (thinkpad-p53) for GPU-accelerated Piper synthesis, and an **NVIDIA Orin Nano** (orin-nano) for the heavyweight GPT-SoVITS v2/v3 voice-cloning engine. All deployments are driven by Ansible playbooks in `homelab-iac/playbooks/`, with supporting scripts in `homelab-iac/files/`.

---

## 1. What Is Installed and Configured

| Component | Node | Purpose |
|-----------|------|---------|
| Piper ONNX TTS (native Alpine) | pi4-worker-01 | Lightweight speech synthesis via `py3-onnxruntime` + `espeak-ng` |
| Piper TTS HTTP Server (Ubuntu) | thinkpad-p53 | GPU-accelerated Piper server with CUDA execution provider |
| GPT-SoVITS v2/v3 engine | orin-nano | Voice-cloning / fine-tuned neural TTS |
| GPT-SoVITS FastAPI adapter | orin-nano | HTTP API on port **8880** bridging Kokoro-compatible requests to GPT-SoVITS |
| Autonomous nightly voice optimizer | orin-nano | Scheduled retraining and weight promotion |
| Fine-tuning pipeline | orin-nano | One-shot dataset prep + FP32 training on verified clips |

---

## 2. What Each Service Does in Plain English

### Alpine Native Piper TTS (`deploy_raphael_tts_alpine.yml`)

Installs `ffmpeg`, `yt-dlp`, `espeak-ng`, and `py3-onnxruntime` via `apk`. Downloads the **en_US-amy-medium** Piper voice model (`.onnx` + `.onnx.json`) from HuggingFace. Creates a directory tree at `/opt/raphael-tts/` with subdirectories for models, references, output, and scripts. Deploys:

- **`extract_ref.sh`** — pulls a reference audio clip from a YouTube video (specific timestamp range), normalizes it with `ffmpeg` (highpass/lowpass/loudnorm), and saves a clean 22 kHz mono WAV.
- **`raphael_speak.py`** — a synthesis wrapper that runs espeak-ng phonemization and ONNX inference to produce speech audio.

No GPU required; runs entirely on CPU with pre-built Alpine packages.

### Ubuntu GPU Piper Server (`deploy_raphael_tts_ubuntu.yml`)

Installs system dependencies via `apt`, creates a Python venv at `/opt/piper/venv` with `onnxruntime-gpu` and `numpy`. Downloads the same Amy voice model into `/opt/piper/voices/`. Deploys a **`server.py`** that:

1. Loads the ONNX model with `CUDAExecutionProvider` (falls back to CPU).
2. Accepts HTTP requests via `ThreadingHTTPServer`.
3. Phonemizes input text with `espeak-ng --ipa=3`.
4. Runs inference and returns audio.

### GPT-SoVITS Engine (`deploy-gpt-sovits.yml`)

Installs CUDA 12.6 libraries, cuDNN 9, build tools (`cmake`, `build-essential`, `libopenblas-dev`), and audio libraries (`ffmpeg`, `sox`). Clones the GPT-SoVITS repo from GitHub, sets up a venv at `/opt/gpt-sovits/venv`, and installs Jetson-specific wheels from `jp6-cu126` releases. Deploys a **FastAPI adapter** (`tts_adapter_server.py`) on port **8880** that replaces the original Kokoro-compatible `server.py` (backed up as `server.py.kokoro.bak`). Two systemd services are managed: `gpt-sovits-backend` (the inference engine on port **9880**) and `raphael-tts` (the adapter).

### Fine-Tuning Pipeline (`finetune-gpt-sovits.yml`)

Stops both inference services to free the Orin Nano's unified memory, then runs `run_sage_finetune.py` with FP32 precision. Sets `LD_LIBRARY_PATH` to include CUDA, cuSPARSELt, and CUPTI paths. The job runs asynchronously (up to 30 minutes, polled every 15 seconds). After training completes, restarts both services and waits for port 9880 to open.

### Autonomous Nightly Optimizer (`nightly-tts-train.yml`)

Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`. Creates a systemd oneshot service (`raphael-tts-nightly-train.service`) triggered by a timer at **03:00 AM daily**. Grants the `maynard` user passwordless `systemctl` control over only the two TTS services via a sudoers drop-in at `/etc/sudoers.d/raphael-tts-train`. The optimizer script can restart `gpt-sovits-backend` after writing new inference configs.

---

## 3. How It Is Deployed and Wired Together

### Playbook Inventory

| Playbook | Target Host | Key Actions |
|----------|-------------|-------------|
| `deploy_raphael_tts_alpine.yml` | pi4-worker-01 | `apk` install, model download, script deploy |
| `deploy_raphael_tts_ubuntu.yml` | thinkpad-p53 | `apt` install, venv + `onnxruntime-gpu`, HTTP server deploy |
| `deploy-gpt-sovits.yml` | orin-nano | CUDA/cuDNN install, repo clone, adapter deploy, systemd start |
| `finetune-gpt-sovits.yml` | orin-nano | Stop services → FP32 training → restart → wait for port 9880 |
| `nightly-tts-train.yml` | orin-nano | Deploy optimizer script, sudoers rule, systemd timer at 03:00 |

### Ports and Services

| Service | Node | Port | Type |
|---------|------|------|------|
| Piper HTTP Server | thinkpad-p53 | (default `ThreadingHTTPServer`) | `ThreadingHTTPServer` |
| GPT-SoVITS Backend | orin-nano | **9880** | Inference engine |
| GPT-SoVITS FastAPI Adapter | orin-nano | **8880** | HTTP bridge (Kokoro-compatible) |
| Nightly Trainer Timer | orin-nano | N/A | systemd oneshot at 03:00 |

### Data Flow

```
User Request
    │
    ▼
raphael-tts adapter (:8880, orin-nano)
    │  translates Kokoro-compatible API calls
    ▼
gpt-sovits-backend (:9880, orin-nano)
    │  runs GPT-SoVITS v2/v3 inference on CUDA
    ▼
Audio response returned
```

For the lighter-weight path on Ubuntu:

```
User Request → Piper server.py (thinkpad-p53)
    → espeak-ng phonemization
    → ONNX inference (CUDA or CPU)
    → Audio response
```

### Key Directories on orin-nano

| Path | Contents |
|------|----------|
| `/opt/gpt-sovits/` | Engine root (repo, venv, custom weights) |
| `/opt/gpt-sovits/custom_weights/` | Trained model weights + `backup_prev/` |
| `/opt/raphael-tts-dataset/train_sage/` | Training scripts, wavs, optimizer |
| `/opt/raphael-tts-dataset/isolated/` | Isolated audio clips for training |
| `/opt/raphael-tts-dataset/nightly_eval/` | Eval outputs, `state.json`, `history.jsonl` |
| `/opt/raphael-multimodal/tts/` | Adapter `server.py` (port 8880) |

### systemd Units on orin-nano

| Unit | Type | Purpose |
|------|------|---------|
| `gpt-sovits-backend` | service | GPT-SoVITS inference on port 9880 |
| `raphael-tts` | service | FastAPI adapter on port 8880 |
| `raphael-tts-nightly-train.service` | oneshot | Runs `autonomous_voice_optimizer.py` |
| `raphael-tts-nightly-train.timer` | timer | Triggers nightly train at 03:00 |

All units are `enabled` and `WantedBy=multi-user.target`. The nightly trainer uses `LD_LIBRARY_PATH` pointing to CUDA 12.6, cuDNN, cuSPARSELt, and CUPTI libraries within the venv and system paths.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 12:29 PM EST.*
