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

Installs CUDA 12.6 libraries, cuDNN 9, build tools (`cmake`, `build-essential`, `libopenblas-dev`), and audio libraries (`ffmpeg`, `sox`) on orin-nano. Clones the GPT-SoVITS repository, sets up a Python venv, and installs Jetson-specific wheels from `jp6-cu126` releases. Deploys a **FastAPI adapter** (`tts_adapter_server.py`) on **port 8880** that translates Kokoro-compatible API requests into GPT-SoVITS inference calls. The original Kokoro `server.py` is backed up before replacement. Two systemd units are restarted: `gpt-sovits-backend` (the core engine on port **9880**) and `raphael-tts` (the adapter).

### Fine-Tuning Pipeline (`finetune-gpt-sovits.yml`)

Stops both inference services to free the Orin Nano's unified memory, then runs `run_sage_finetune.py` with an extended `LD_LIBRARY_PATH` covering CUDA 12.6, cuDSS, and cuSPARSELt libraries. The script performs dataset preparation and FP32 fine-tuning (both SoVITS and GPT stages) asynchronously with a 30-minute timeout. After training completes, both services are restarted and the playbook waits for port 9880 to open (120-second timeout).

### Autonomous Nightly Optimizer (`nightly-tts-train.yml`)

Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/` and installs a **systemd oneshot service** (`raphael-tts-nightly-train.service`) triggered by a timer at **03:00 AM daily**. The service runs as user `maynard` with the same CUDA library paths. A sudoers rule (`/etc/sudoers.d/raphael-tts-train`) grants passwordless `systemctl start/stop/restart` for only the two TTS services, allowing the optimizer to restart inference after weight promotion. The optimizer script (`nightly_tts_trainer.py` / `autonomous_voice_optimizer.py`) manages evaluation directories, weight backups, state tracking (`state.json`, `history.jsonl`), and writes updated `tts_infer.yaml` configs before restarting the backend.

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

| Service | Port | Node | Systemd Unit |
|---------|------|------|--------------|
| GPT-SoVITS backend (inference) | 9880 | orin-nano | `gpt-sovits-backend` |
| GPT-SoVITS FastAPI adapter | 8880 | orin-nano | `raphael-tts` |
| Piper HTTP server | (default) | thinkpad-p53 | — |
| Nightly training timer | — | orin-nano | `raphael-tts-nightly-train.timer` |

### Data Flow

1. **Inference requests** arrive at orin-nano:8880 (Kokoro-compatible format) → FastAPI adapter translates → GPT-SoVITS backend on 9880 → synthesized audio returned.
2. **Nightly optimizer** (03:00 AM) evaluates current weights, runs retraining if warranted, promotes new weights to `/opt/gpt-sovits/custom_weights/`, backs up previous weights to `backup_prev/`, rewrites `tts_infer.yaml`, and restarts `gpt-sovits-backend`.
3. **Manual fine-tuning** stops both services, runs FP32 training on verified clips from `/opt/raphael-tts-dataset/isolated/`, then restarts services with new weights.

### Key Design Decisions

- **Base64-encoded URLs** in Alpine/Ubuntu playbooks prevent clipboard/terminal path stripping during copy-paste.
- **Sudoers scoping** limits the nightly optimizer to only TTS-related systemctl commands — no blanket sudo.
- **Memory management**: fine-tuning explicitly stops inference services because the Orin Nano shares unified memory between GPU and CPU.
- **Fallback providers**: the Ubuntu Piper server lists both `CUDAExecutionProvider` and `CPUExecutionProvider`, ensuring graceful degradation if CUDA is unavailable.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 10:21 AM EST.*
