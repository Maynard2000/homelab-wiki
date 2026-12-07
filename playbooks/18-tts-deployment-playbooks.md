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

This is the primary TTS endpoint for general-purpose speech on the homelab.

### GPT-SoVITS Engine (`deploy-gpt-sovits.yml`)

Targets **orin-nano**. Installs heavy build and audio libraries (`cmake`, `build-essential`, `libopenblas-dev`, `ffmpeg`, `sox`, CUDA 12.6 libraries, cuDNN 9). Clones the GPT-SoVITS repo from GitHub, sets up a venv at `/opt/gpt-sovits/venv`, and installs Jetson-specific wheels from `jp6-cu126` releases. Deploys a **FastAPI adapter** (`tts_adapter_server.py`) that replaces the existing Kokoro `server.py` (backed up as `server.py.kokoro.bak`) and listens on **port 8880**. After deployment, the playbook reloads systemd and restarts both `gpt-sovits-backend` and `raphael-tts` services.

### Fine-Tuning Pipeline (`finetune-gpt-sovits.yml`)

A one-shot playbook that:

1. **Stops** `raphael-tts` and `gpt-sovits-backend` to free the Orin Nano's unified memory.
2. Copies `run_sage_finetune.py` to `/opt/raphael-tts-dataset/train_sage/`.
3. Runs dataset preparation and FP32 fine-tuning (SoVITS + GPT stages) with a 30-minute async timeout.
4. Restarts both services with the new weights.
5. Waits for GPT-SoVITS backend port **9880** to open (120-second timeout).

### Autonomous Nightly Voice Optimizer (`nightly-tts-train.yml`)

Deploys `autonomous_voice_optimizer.py` to orin-nano and installs a **systemd oneshot service** (`raphael-tts-nightly-train.service`) triggered by a timer at **03:00 AM daily**. The service runs as user `maynard` with full CUDA `LD_LIBRARY_PATH` configured. A sudoers rule (`/etc/sudoers.d/raphael-tts-train`) grants passwordless `systemctl start/stop/restart` for only the two TTS services. The optimizer script evaluates synthesis quality, promotes better weights, and restarts the backend automatically.

---

## 3. How It Is Deployed and Wired Together

### Playbook-to-Node Mapping

| Playbook | Target Host | Key Paths |
|----------|-------------|-----------|
| `deploy_raphael_tts_alpine.yml` | pi4-worker-01 | `/opt/raphael-tts/` |
| `deploy_raphael_tts_ubuntu.yml` | thinkpad-p53 | `/opt/piper/`, `/opt/raphael-tts/` |
| `deploy-gpt-sovits.yml` | orin-nano | `/opt/gpt-sovits/`, `/opt/raphael-multimodal/tts/` |
| `finetune-gpt-sovits.yml` | orin-nano | `/opt/raphael-tts-dataset/train_sage/` |
| `nightly-tts-train.yml` | orin-nano | `/opt/raphael-tts-dataset/train_sage/` |

### Ports and Services

| Service | Port | Node | Protocol |
|---------|------|------|----------|
| GPT-SoVITS backend | 9880 | orin-nano | HTTP (internal) |
| GPT-SoVITS FastAPI adapter | 8880 | orin-nano | HTTP (Kokoro-compatible) |
| Piper TTS HTTP server | (default) | thinkpad-p53 | HTTP |

### Systemd Units on orin-nano

| Unit | Type | Trigger |
|------|------|---------|
| `gpt-sovits-backend` | service | Manual / playbook restart |
| `raphael-tts` | service | Manual / playbook restart |
| `raphael-tts-nightly-train.service` | oneshot | Timer at 03:00 daily |

### Data Flow

1. **Text input** arrives at the FastAPI adapter (port 8880) on orin-nano or the Piper server on thinkpad-p53.
2. **Phonemization** is handled by `espeak-ng --ipa=3` on all nodes.
3. **Inference** runs via ONNX Runtime (CPU on Alpine, CUDA on Ubuntu/Orin) or the GPT-SoVITS neural engine.
4. **Nightly optimizer** re-evaluates output quality, retrains if improvements are found, writes new weights to `/opt/gpt-sovits/custom_weights/`, updates `tts_infer.yaml`, and restarts `gpt-sovits-backend` — all without human intervention.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 08:04 AM EST.*
