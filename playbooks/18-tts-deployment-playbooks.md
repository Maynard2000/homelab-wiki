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

Installs CUDA 12.6 libraries, cuDNN 9, build tools (`cmake`, `build-essential`, `libopenblas-dev`), and audio libraries (`ffmpeg`, `sox`). Clones the GPT-SoVITS repository from GitHub. Sets up a Python venv at `/opt/gpt-sovits/venv`. Installs a **FastAPI adapter** (`tts_adapter_server.py`) on port **8880** that replaces the original Kokoro `server.py` (backed up as `server.py.kokoro.bak`). The adapter bridges Kokoro-compatible HTTP requests to the GPT-SoVITS backend on port **9880**. Two systemd services are managed: `gpt-sovits-backend` and `raphael-tts`.

### Fine-Tuning Pipeline (`finetune-gpt-sovits.yml`)

Stops both inference services to free the Orin Nano's unified memory. Runs `run_sage_finetune.py` with an extended `LD_LIBRARY_PATH` covering CUDA, cuDSS, and cuSPARSELt libraries. Performs dataset preparation and FP32 fine-tuning (both SoVITS and GPT stages). Restarts services with new weights and waits for port 9880 to become available (120-second timeout).

### Autonomous Nightly Optimizer (`nightly-tts-train.yml`)

Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`. Configures a **sudoers rule** granting user `maynard` passwordless `systemctl` control over only the two TTS services. Installs a **oneshot systemd service** (`raphael-tts-nightly-train.service`) triggered by a **daily timer at 03:00 AM**. The optimizer script evaluates synthesis quality, decides whether retraining is warranted, and promotes improved weights.

---

## 3. How It Is Deployed and Wired Together

### Playbook Inventory

| Playbook | Target Host | Key Actions |
|----------|-------------|-------------|
| `deploy_raphael_tts_alpine.yml` | pi4-worker-01 | `apk` install, model download, script deploy |
| `deploy_raphael_tts_ubuntu.yml` | thinkpad-p53 | `apt` install, venv + `onnxruntime-gpu`, HTTP server deploy |
| `deploy-gpt-sovits.yml` | orin-nano | CUDA libs, repo clone, FastAPI adapter on :8880, systemd restart |
| `finetune-gpt-sovits.yml` | orin-nano | Stop services → FP32 train → restart → wait for :9880 |
| `nightly-tts-train.yml` | orin-nano | Deploy optimizer script, sudoers rule, systemd timer at 03:00 |

### Port Map

| Port | Service | Node | Role |
|------|---------|------|------|
| **8880** | GPT-SoVITS FastAPI adapter | orin-nano | Kokoro-compatible HTTP entry point |
| **9880** | GPT-SoVITS backend | orin-nano | Native inference engine |

### Systemd Units (orin-nano)

| Unit | Type | Trigger |
|------|------|---------|
| `gpt-sovits-backend` | service | Manual / playbook restart |
| `raphael-tts` | service | Manual / playbook restart |
| `raphael-tts-nightly-train.service` | oneshot | Timer at 03:00 daily |
| `raphael-tts-nightly-train.timer` | timer | Enabled at deploy |

### Data Flow

```
User Request
    │
    ▼
:8880 (FastAPI adapter, orin-nano)
    │
    ▼
:9880 (GPT-SoVITS backend, orin-nano)
    │
    ▼
Synthesized Audio ← fine-tuned weights
                      ▲
                      │ (nightly retrain at 03:00)
                      │
         autonomous_voice_optimizer.py
         evaluates quality → retrains if needed
         → writes new weights to /opt/gpt-sovits/custom_weights/
         → restarts gpt-sovits-backend
```

### Key Paths

| Path | Contents |
|------|----------|
| `/opt/raphael-tts/` | Alpine TTS scripts, models, refs, output |
| `/opt/piper/` | Ubuntu GPU Piper server + venv |
| `/opt/gpt-sovits/` | GPT-SoVITS repo, venv, custom weights |
| `/opt/raphael-tts-dataset/` | Training data, isolated clips, nightly eval state |
| `/opt/raphael-multimodal/tts/` | FastAPI adapter (port 8880) |

### Security & Permissions

- All files owned by user `maynard` with mode `0644` (scripts) or `0755` (executables).
- Sudoers restricted to only `systemctl start/stop/restart` for the two TTS services.
- Model URLs base64-encoded in playbooks to prevent terminal path stripping.
- Original Kokoro server preserved as `.kokoro.bak` before adapter replacement.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 17:55 UTC.*
