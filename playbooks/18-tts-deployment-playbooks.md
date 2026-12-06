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

This node serves as the primary low-latency TTS endpoint when GPU acceleration is available.

### GPT-SoVITS v2/v3 Engine (`deploy-gpt-sovits.yml`)

Targets **orin-nano**. Installs a large set of system libraries: `git`, `git-lfs`, `cmake`, `build-essential`, `libopenblas-dev`, `libomp-dev`, `ffmpeg`, `sox`, `libsox-fmt-all`, plus CUDA 12.6 libraries (`cuda-libraries-12-6`, `libcudnn9-cuda-12`, `cuda-cupti-12-6`). Clones the GPT-SoVITS repo from GitHub and sets up a venv at `/opt/gpt-sovits/venv`.

Deploys a **FastAPI adapter** (`tts_adapter_server.py`) that replaces the existing Kokoro `server.py` (backed up as `server.py.kokoro.bak`) at `/opt/raphael-multimodal/tts/server.py`. This adapter listens on **port 8880** and translates Kokoro-compatible HTTP requests into GPT-SoVITS inference calls.

After deployment, the playbook reloads systemd and restarts two services: **`gpt-sovits-backend`** and **`raphael-tts`**.

### Fine-Tuning Pipeline (`finetune-gpt-sovits.yml`)

A one-shot playbook that:

1. **Stops** both `raphael-tts` and `gpt-sovits-backend` to free the Orin Nano's unified memory.
2. Copies `run_sage_finetune.py` to `/opt/raphael-tts-dataset/train_sage/`.
3. Runs dataset preparation and FP32 fine-tuning (SoVITS + GPT stages) with a 30-minute async timeout.
4. Restarts both services with the new fine-tuned weights.
5. Waits for the GPT-SoVITS backend to open on **port 9880** (120-second timeout).

### Autonomous Nightly Voice Optimizer (`nightly-tts-train.yml`)

Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/` and registers a **systemd oneshot service** (`raphael-tts-nightly-train.service`) triggered by a timer at **03:00 AM daily**. The optimizer script:

- Writes a `tts_infer.yaml` config pointing to the latest promoted weights (S1 and S2 stages, v2 model, CUDA device, FP32).
- Restarts `gpt-sovits-backend` via `sudo systemctl restart` to pick up new weights.
- Tracks state in `/opt/raphael-tts-dataset/nightly_eval/state.json` and history in `history.jsonl`.

A sudoers rule (`/etc/sudoers.d/raphael-tts-train`) grants the `maynard` user passwordless `systemctl` control over only the two TTS services.

---

## 3. How It Is Deployed and Wired Together

### Playbook Inventory

| Playbook | Target Host | Key Actions |
|----------|-------------|-------------|
| `deploy_raphael_tts_alpine.yml` | pi4-worker-01 | `apk` install, model download, script deploy |
| `deploy_raphael_tts_ubuntu.yml` | thinkpad-p53 | `apt` install, venv + `onnxruntime-gpu`, HTTP server deploy |
| `deploy-gpt-sovits.yml` | orin-nano | CUDA libs, repo clone, FastAPI adapter on port 8880 |
| `finetune-gpt-sovits.yml` | orin-nano | Stop services → train → restart → wait port 9880 |
| `nightly-tts-train.yml` | orin-nano | Deploy optimizer, systemd timer at 03:00 |

### Ports and Services

| Service | Node | Port | Protocol |
|---------|------|------|----------|
| Piper HTTP Server (`server.py`) | thinkpad-p53 | (default HTTP) | HTTP |
| GPT-SoVITS FastAPI Adapter | orin-nano | **8880** | HTTP (Kokoro-compatible) |
| GPT-SoVITS Backend | orin-nano | **9880** | HTTP (internal inference) |

### Systemd Units on orin-nano

| Unit | Type | Trigger |
|------|------|---------|
| `gpt-sovits-backend` | service | Manual / playbook restart |
| `raphael-tts` | service | Manual / playbook restart |
| `raphael-tts-nightly-train.service` | oneshot | Timer at 03:00 daily |
| `raphael-tts-nightly-train.timer` | timer | Persistent, enabled |

### Data Flow Summary

1. **Text input** arrives at the FastAPI adapter (port 8880) or the Ubuntu Piper server.
2. The adapter forwards to the GPT-SoVITS backend (port 9880) for neural voice-cloned synthesis.
3. The nightly optimizer evaluates output quality, promotes better weights from `/opt/gpt-sovits/custom_weights/`, and restarts the backend to serve improved speech.
4. The Alpine worker runs fully offline CPU inference for lightweight or fallback scenarios.

All deployments are idempotent (using `creates:` guards, `force: false` backups) and owned by the `maynard` user throughout.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 20:00 UTC.*
