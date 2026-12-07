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

Installs build tools (`cmake`, `build-essential`, `git-lfs`), audio libraries (`ffmpeg`, `sox`), and CUDA 12.6 / cuDNN 9 dependencies on the Orin Nano. Clones the GPT-SoVITS repo from GitHub, sets up a Python venv at `/opt/gpt-sovits/venv`, and installs Jetson-specific wheels from a pre-built release. Deploys a **FastAPI adapter** (`tts_adapter_server.py`) on **port 8880** that translates Kokoro-compatible API requests into GPT-SoVITS inference calls. The original Kokoro `server.py` is backed up before replacement. Both `gpt-sovits-backend` and `raphael-tts` systemd units are reloaded and restarted.

### Fine-Tuning Pipeline (`finetune-gpt-sovits.yml`)

Stops inference services to free the Orin Nano's unified memory, then runs `run_sage_finetune.py` which performs dataset preparation and FP32 fine-tuning (both SoVITS and GPT stages). After training completes, restarts both backend services and waits for port **9880** to become available (up to 120 seconds).

### Autonomous Nightly Optimizer (`nightly-tts-train.yml`)

Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`. Configures a **systemd oneshot service** (`raphael-tts-nightly-train.service`) triggered by a timer at **03:00 AM daily**. The optimizer script:

- Evaluates current synthesis quality against stored state/history files.
- Runs retraining if warranted, using the GPT-SoVITS venv.
- Writes updated `tts_infer.yaml` config pointing to new weights.
- Restarts `gpt-sovits-backend` via `sudo systemctl` (passwordless sudoers rule scoped to TTS services only).

Key paths: weights in `/opt/gpt-sovits/custom_weights/`, backups in `backup_prev/`, evaluation state in `/opt/raphael-tts-dataset/nightly_eval/`.

---

## 3. How It Is Deployed and Wired Together

### Playbook Inventory

| Playbook | Target Host | Key Actions |
|----------|-------------|-------------|
| `deploy_raphael_tts_alpine.yml` | pi4-worker-01 | `apk` install, model download, script deploy |
| `deploy_raphael_tts_ubuntu.yml` | thinkpad-p53 | `apt` install, venv + `onnxruntime-gpu`, HTTP server deploy |
| `deploy-gpt-sovits.yml` | orin-nano | CUDA deps, repo clone, venv, FastAPI adapter on 8880 |
| `finetune-gpt-sovits.yml` | orin-nano | Stop services → FP32 train → restart → wait port 9880 |
| `nightly-tts-train.yml` | orin-nano | Deploy optimizer script, systemd service + 03:00 timer |

### Ports and Services

| Service | Port | Node | Protocol |
|---------|------|------|----------|
| GPT-SoVITS backend (native) | 9880 | orin-nano | HTTP (internal) |
| GPT-SoVITS FastAPI adapter | 8880 | orin-nano | HTTP (Kokoro-compatible) |
| Piper HTTP server | (default) | thinkpad-p53 | HTTP |

### Systemd Units (orin-nano)

| Unit | Type | Trigger |
|------|------|---------|
| `gpt-sovits-backend` | service | Manual / playbook restart |
| `raphael-tts` | service | Manual / playbook restart |
| `raphael-tts-nightly-train.service` | oneshot | Timer at 03:00 daily |
| `raphael-tts-nightly-train.timer` | timer | Persistent, enabled |

### Data Flow

```
User Request → port 8880 (FastAPI adapter)
                    ↓
            GPT-SoVITS inference (port 9880 internal)
                    ↓
            Synthesized audio returned

Nightly (03:00):
  autonomous_voice_optimizer.py
    → evaluates quality
    → retrains if needed (FP32, CUDA)
    → promotes weights to custom_weights/
    → updates tts_infer.yaml
    → restarts gpt-sovits-backend
```

### Security and Permissions

- All files owned by user `maynard`.
- Sudoers rule at `/etc/sudoers.d/raphael-tts-train` grants passwordless `systemctl` control **only** for `gpt-sovits-backend` and `raphael-tts` (start/stop/restart).
- Voice model URLs are base64-encoded in playbooks to prevent clipboard/terminal path stripping.
- Fine-tuning runs as `become: false` (unprivileged) with explicit `LD_LIBRARY_PATH` for CUDA libraries.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 09:21 PM EST.*
