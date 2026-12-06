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

This provides a faster, GPU-backed TTS endpoint for the Ubuntu node.

### GPT-SoVITS Engine (`deploy-gpt-sovits.yml`)

Targets **orin-nano** (ARM64 + CUDA 12.6). Installs build tools (`cmake`, `build-essential`, `git-lfs`), audio libraries (`ffmpeg`, `sox`), and CUDA runtime packages (`cuda-libraries-12-6`, `libcudnn9-cuda-12`, `cuda-cupti-12-6`). Clones the GPT-SoVITS repo from `github.com/RVC-Boss/GPT-SoVITS` into `/opt/gpt-sovits/`. Creates a dedicated venv at `/opt/gpt-sovits/venv`.

Then deploys a **FastAPI adapter** (`tts_adapter_server.py`) into `/opt/raphael-multimodal/tts/server.py`, backing up the original Kokoro server first. This adapter listens on **port 8880** and translates incoming TTS requests into GPT-SoVITS inference calls.

Finally, reloads systemd and restarts two services:
- **`gpt-sovits-backend`** — the core inference process.
- **`raphael-tts`** — the higher-level TTS orchestration service.

### Fine-Tuning Pipeline (`finetune-gpt-sovits.yml`)

A one-shot playbook that:

1. **Stops** `raphael-tts` and `gpt-sovits-backend` to free the Orin Nano's unified memory.
2. Ensures `/opt/raphael-tts-dataset/train_sage/` exists.
3. Copies `run_sage_finetune.py` and executes it with the GPT-SoVITS venv Python, setting `LD_LIBRARY_PATH` for CUDA libraries. Runs asynchronously (up to 30 minutes, polling every 15 s).
4. **Restarts** both services with the new fine-tuned weights.
5. Waits for port **9880** on localhost to confirm the backend is ready (120 s timeout).

### Nightly Voice Optimizer (`nightly-tts-train.yml`)

Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`. Configures:

- A **sudoers rule** (`/etc/sudoers.d/raphael-tts-train`) allowing user `maynard` to start/stop/restart `gpt-sovits-backend` and `raphael-tts` without a password.
- A **systemd oneshot service** (`raphael-tts-nightly-train.service`) that runs the optimizer script with the correct `LD_LIBRARY_PATH`.
- A **systemd timer** (`raphael-tts-nightly-train.timer`) triggered daily at **03:00 AM**.

The optimizer script (successor to the deprecated `nightly_tts_trainer.py`) evaluates synthesis quality, promotes improved weights, updates `tts_infer.yaml` config, and restarts the backend automatically.

---

## 3. How It Is Deployed and Wired Together

### Ports and Services

| Service | Port | Node | Protocol |
|---------|------|------|----------|
| GPT-SoVITS backend | 9880 | orin-nano | HTTP (internal) |
| GPT-SoVITS FastAPI adapter | 8880 | orin-nano | HTTP (Kokoro-compatible) |
| Piper HTTP server | (default) | thinkpad-p53 | HTTP |

### Systemd Units

| Unit | Type | Node | Trigger |
|------|------|------|---------|
| `gpt-sovits-backend` | (persistent) | orin-nano | Manual / playbook restart |
| `raphael-tts` | (persistent) | orin-nano | Manual / playbook restart |
| `raphael-tts-nightly-train.service` | oneshot | orin-nano | Timer at 03:00 daily |
| `raphael-tts-nightly-train.timer` | timer | orin-nano | Enabled at deploy |

### Data Flow

```
User Request
    │
    ▼
raphael-tts (port 8880 adapter)
    │
    ▼
gpt-sovits-backend (port 9880, CUDA inference)
    │
    ▼
Synthesized audio output
```

For nightly retraining:

```
Timer (03:00) → autonomous_voice_optimizer.py
    → evaluates current weights
    → retrains if improved
    → writes new weights to /opt/gpt-sovits/custom_weights/
    → updates tts_infer.yaml
    → sudo systemctl restart gpt-sovits-backend
```

### Key Paths

| Path | Contents |
|------|----------|
| `/opt/raphael-tts/` | Alpine worker TTS scripts + models |
| `/opt/piper/` | Ubuntu GPU Piper server + venv |
| `/opt/gpt-sovits/` | GPT-SoVITS repo, venv, custom weights |
| `/opt/raphael-multimodal/tts/` | FastAPI adapter (port 8880) |
| `/opt/raphael-tts-dataset/` | Training data, isolated clips, nightly eval state |

All playbooks run with `become: true` (root), deploy files owned by `maynard`, and use base64-encoded URLs to avoid terminal/clipboard corruption during automated runs.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 15:57 UTC.*
