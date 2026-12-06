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

Installs CUDA 12.6 libraries, cuDNN 9, build tools (`cmake`, `build-essential`, `libopenblas-dev`), and audio libraries (`ffmpeg`, `sox`) on orin-nano. Clones the GPT-SoVITS repository, sets up a Python venv, and installs Jetson-specific wheels from `nicolofranceschi/jetson-wheels` (jp6-cu126 release). Deploys a **FastAPI adapter** (`tts_adapter_server.py`) that replaces the original Kokoro `server.py` (backed up as `server.py.kokoro.bak`) and listens on **port 8880**. The adapter translates Kokoro-compatible HTTP requests into GPT-SoVITS inference calls. After deployment, both `gpt-sovits-backend` and `raphael-tts` systemd units are reloaded and restarted.

### Fine-Tuning Pipeline (`finetune-gpt-sovits.yml`)

Stops inference services to free the Orin Nano's unified memory, then runs `run_sage_finetune.py` with a comprehensive `LD_LIBRARY_PATH` covering CUDA 12.6, cuDNN, and Jetson-specific libraries. The script performs dataset preparation and FP32 fine-tuning (both SoVITS and GPT stages) asynchronously with a 30-minute timeout. After training completes, inference services are restarted and the playbook waits for port **9880** (the GPT-SoVITS backend) to become available.

### Autonomous Nightly Optimizer (`nightly-tts-train.yml`)

Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/` and configures a **systemd oneshot service** (`raphael-tts-nightly-train.service`) triggered by a timer at **03:00 AM daily**. The optimizer script:

- Evaluates synthesis quality against stored references.
- Promotes or rolls back model weights in `/opt/gpt-sovits/custom_weights/` (with backups in `backup_prev/`).
- Updates `tts_infer.yaml` configuration and restarts `gpt-sovits-backend` to pick up new weights.
- Tracks state in `state.json` and history in `history.jsonl`.

A sudoers rule (`/etc/sudoers.d/raphael-tts-train`) grants the `maynard` user passwordless `systemctl` control over only the two TTS services.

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
| Piper HTTP server | (default) | thinkpad-p53 | HTTP |

### Systemd Units on orin-nano

| Unit | Type | Trigger |
|------|------|---------|
| `gpt-sovits-backend` | service | Manual / playbook restart |
| `raphael-tts` | service | Manual / playbook restart |
| `raphael-tts-nightly-train.service` | oneshot | Timer at 03:00 daily |

### Data Flow

1. **Inference requests** arrive at port 8880 (adapter) or the Piper server on thinkpad-p53.
2. The adapter on orin-nano forwards to the GPT-SoVITS backend on port 9880 for voice-cloned synthesis.
3. The nightly optimizer evaluates output quality, swaps weights if improved, and restarts the backend.
4. Fine-tuning runs manually via `finetune-gpt-sovits.yml`, stopping services first to reclaim memory, then restarting with new weights.

All playbooks use `become: true` for privileged operations, run as user `maynard`, and leverage base64-encoded URLs to avoid terminal path-stripping issues during model downloads.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 23:55 UTC.*
