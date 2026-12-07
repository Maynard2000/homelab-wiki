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

Installs CUDA 12.6 libraries, cuDNN 9, build tools (`cmake`, `build-essential`, `libopenblas-dev`), and audio libraries (`ffmpeg`, `sox`) on the Orin Nano. Clones the GPT-SoVITS repository and sets up a Python venv at `/opt/gpt-sovits/venv`. Deploys a **FastAPI adapter** (`tts_adapter_server.py`) on **port 8880** that translates Kokoro-compatible HTTP requests into GPT-SoVITS inference calls. The original Kokoro `server.py` is backed up before replacement. Two systemd services are managed:

- **`gpt-sovits-backend`** — the core GPT-SoVITS inference server (port **9880**).
- **`raphael-tts`** — the FastAPI adapter on port 8880.

### Fine-Tuning Pipeline (`finetune-gpt-sovits.yml`)

Stops both inference services to free the Orin Nano's unified memory, then runs `run_sage_finetune.py` which performs dataset preparation and FP32 fine-tuning (SoVITS + GPT stages). After training completes, restarts both services with the new weights and waits for port 9880 to confirm the backend is healthy.

### Autonomous Nightly Optimizer (`nightly-tts-train.yml`)

Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`. Configures a **systemd oneshot service** (`raphael-tts-nightly-train.service`) triggered by a timer at **03:00 AM daily**. The optimizer script can:

- Evaluate current synthesis quality against stored references.
- Retrain on verified clips and promote improved weights.
- Restart `gpt-sovits-backend` via passwordless sudo (scoped to only the two TTS services).

The nightly trainer (`nightly_tts_trainer.py`) manages state in `/opt/raphael-tts-dataset/nightly_eval/` with `state.json` and `history.jsonl` for tracking weight versions and evaluation scores.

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
| Raphael TTS adapter (FastAPI) | 8880 | orin-nano | HTTP (Kokoro-compatible) |
| Piper HTTP server | (default) | thinkpad-p53 | HTTP |

### Systemd Units (orin-nano)

| Unit | Type | Trigger |
|------|------|---------|
| `gpt-sovits-backend` | service | Manual / restart by optimizer |
| `raphael-tts` | service | Manual / restart by optimizer |
| `raphael-tts-nightly-train.service` | oneshot | Timer at 03:00 daily |
| `raphael-tts-nightly-train.timer` | timer | Enabled and started |

### Data Flow

1. **Client request** hits the FastAPI adapter on port 8880 (Kokoro-compatible format).
2. Adapter forwards to `gpt-sovits-backend` on port 9880 for neural inference.
3. Nightly optimizer evaluates output, optionally retrains, writes new weights to `/opt/gpt-sovits/custom_weights/`, updates `tts_infer.yaml`, and restarts the backend.
4. Alpine and Ubuntu nodes serve as lightweight fallback or batch synthesis endpoints using the same Amy voice model via ONNX Runtime.

### Security and Permissions

- All files owned by user `maynard`.
- Sudoers rule at `/etc/sudoers.d/raphael-tts-train` grants passwordless `systemctl` only for `gpt-sovits-backend` and `raphael-tts` (start/stop/restart).
- Model URLs are base64-encoded in playbooks to prevent terminal/clipboard path stripping.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 11:18 PM EST.*
