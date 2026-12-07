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
4. Runs inference and returns synthesized audio.

### GPT-SoVITS Engine (`deploy-gpt-sovits.yml`)

Installs CUDA 12.6 libraries, cuDNN 9, build tools (`cmake`, `build-essential`, `libopenblas-dev`), and audio libraries (`ffmpeg`, `sox`) on the Orin Nano. Clones the GPT-SoVITS repo, sets up a Python venv at `/opt/gpt-sovits/venv`, and deploys a **FastAPI adapter** (`tts_adapter_server.py`) on **port 8880** that translates Kokoro-compatible API requests into GPT-SoVITS inference calls. The original Kokoro `server.py` is backed up before replacement. Two systemd services are started: `gpt-sovits-backend` (the inference engine on port **9880**) and `raphael-tts` (the adapter).

### Fine-Tuning Pipeline (`finetune-gpt-sovits.yml`)

Stops both TTS services to free the Orin Nano's unified memory, then runs `run_sage_finetune.py` which performs dataset preparation and FP32 fine-tuning (SoVITS + GPT stages) against verified clips in `/opt/raphael-tts-dataset/`. After training completes, restarts both services with the new weights and waits for port 9880 to open.

### Autonomous Nightly Optimizer (`nightly-tts-train.yml`)

Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`, configures a sudoers rule allowing the `maynard` user passwordless `systemctl` control over only the two TTS services, and installs a **systemd oneshot service** (`raphael-tts-nightly-train.service`) triggered by a timer at **03:00 AM daily**. The optimizer script evaluates synthesis quality, promotes improved weights, and restarts the backend automatically.

---

## 3. How It Is Deployed and Wired Together

### Playbook Inventory

| Playbook | Target Host | Key Actions |
|----------|-------------|-------------|
| `deploy_raphael_tts_alpine.yml` | pi4-worker-01 | `apk` install, model download, script deploy |
| `deploy_raphael_tts_ubuntu.yml` | thinkpad-p53 | `apt` install, venv + `onnxruntime-gpu`, HTTP server deploy |
| `deploy-gpt-sovits.yml` | orin-nano | CUDA/cuDNN install, repo clone, FastAPI adapter on 8880, systemd start |
| `finetune-gpt-sovits.yml` | orin-nano | Stop services → FP32 train → restart → wait for port 9880 |
| `nightly-tts-train.yml` | orin-nano | Deploy optimizer script, sudoers rule, systemd timer at 03:00 |

### Ports and Services

| Service | Node | Port | Protocol |
|---------|------|------|----------|
| `raphael-tts` (FastAPI adapter) | orin-nano | 8880 | HTTP (Kokoro-compatible) |
| `gpt-sovits-backend` | orin-nano | 9880 | HTTP (GPT-SoVITS inference) |
| Piper `server.py` | thinkpad-p53 | (default HTTP) | HTTP |

### Systemd Units (orin-nano)

| Unit | Type | Trigger |
|------|------|---------|
| `gpt-sovits-backend` | long-running | Manual / playbook restart |
| `raphael-tts` | long-running | Manual / playbook restart |
| `raphael-tts-nightly-train.service` | oneshot | Timer at 03:00 daily |

### Data Flow

```
User Request → port 8880 (FastAPI adapter)
    → translates to GPT-SoVITS format
    → port 9880 (gpt-sovits-backend)
    → returns synthesized audio

Nightly Timer (03:00) → autonomous_voice_optimizer.py
    → evaluates quality → promotes weights
    → restarts gpt-sovits-backend (via sudoers NOPASSWD)
```

### Key Paths on orin-nano

| Path | Contents |
|------|----------|
| `/opt/gpt-sovits/` | Engine root, venv, custom weights |
| `/opt/gpt-sovits/repo/` | Cloned GPT-SoVITS source |
| `/opt/raphael-multimodal/tts/` | FastAPI adapter (`server.py`) |
| `/opt/raphael-tts-dataset/` | Training data, isolated clips, eval state |
| `/opt/raphael-tts-dataset/train_sage/` | Optimizer script, fine-tune script |

All deployments are idempotent — model downloads use `creates:` guards, services are enabled and restarted only when needed, and the nightly timer ensures continuous voice quality improvement without manual intervention.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 03:07 PM EST.*
