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

Installs heavy build and audio libraries (`cmake`, `build-essential`, `libopenblas-dev`, `ffmpeg`, `sox`, `cuda-libraries-12-6`, `libcudnn9-cuda-12`, `cuda-cupti-12-6`) via `apt`. Clones the GPT-SoVITS repository from GitHub. Sets up a dedicated Python venv at `/opt/gpt-sovits/venv`. Deploys a **FastAPI adapter** (`tts_adapter_server.py`) that replaces the existing Kokoro-compatible `server.py` in `/opt/raphael-multimodal/tts/`, backing up the original as `server.py.kokoro.bak`. The adapter listens on **port 8880** and translates incoming requests into GPT-SoVITS API calls.

### Fine-Tuning Pipeline (`finetune-gpt-sovits.yml`)

Stops inference services (`raphael-tts`, `gpt-sovits-backend`) to free the Orin Nano's unified memory. Runs `run_sage_finetune.py` which performs dataset preparation and FP32 fine-tuning (both SoVITS and GPT stages). After training completes, restarts both services with the new weights and waits for the GPT-SoVITS backend on **port 9880** to become available (120-second timeout).

### Autonomous Nightly Optimizer (`nightly-tts-train.yml`)

Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`. Configures a **systemd oneshot service** (`raphael-tts-nightly-train.service`) triggered by a timer at **03:00 AM daily**. The optimizer script:

- Evaluates synthesis quality against reference clips.
- Promotes or rolls back model weights based on evaluation scores.
- Writes state to `/opt/raphael-tts-dataset/nightly_eval/state.json` and history to `history.jsonl`.
- Restarts `gpt-sovits-backend` after weight changes.

A sudoers rule (`/etc/sudoers.d/raphael-tts-train`) grants the `maynard` user passwordless `systemctl` control over only the two TTS services.

---

## 3. How It Is Deployed and Wired Together

### Playbook Inventory

| Playbook | Target Host | Key Actions |
|----------|-------------|-------------|
| `deploy_raphael_tts_alpine.yml` | pi4-worker-01 | `apk` install, model download, script deploy |
| `deploy_raphael_tts_ubuntu.yml` | thinkpad-p53 | `apt` install, venv + `onnxruntime-gpu`, HTTP server deploy |
| `deploy-gpt-sovits.yml` | orin-nano | `apt` install, repo clone, venv, adapter swap, systemd restart |
| `finetune-gpt-sovits.yml` | orin-nano | Stop services, run training, restart services, wait for port 9880 |
| `nightly-tts-train.yml` | orin-nano | Deploy optimizer script, sudoers rule, systemd service + timer |

### Ports and Services

| Service | Port | Node | Protocol |
|---------|------|------|----------|
| GPT-SoVITS backend | 9880 | orin-nano | HTTP (internal) |
| GPT-SoVITS FastAPI adapter | 8880 | orin-nano | HTTP (Kokoro-compatible) |
| Piper HTTP server | (default `ThreadingHTTPServer`) | thinkpad-p53 | HTTP |

### Systemd Units (orin-nano)

| Unit | Type | Trigger |
|------|------|---------|
| `gpt-sovits-backend` | service | Manual / playbook restart |
| `raphael-tts` | service | Manual / playbook restart |
| `raphael-tts-nightly-train.service` | oneshot | Timer at 03:00 daily |

### Data Flow

1. **Request arrives** at the FastAPI adapter (port 8880) on orin-nano or the Piper server on thinkpad-p53.
2. **Phonemization** via `espeak-ng --ipa=3` converts text to phoneme IDs.
3. **Inference** runs through ONNX Runtime (CPU on Alpine, CUDA on Ubuntu/Orin).
4. **Audio output** is returned as WAV.
5. **Nightly cycle**: the optimizer evaluates output quality, retrains if needed, promotes weights, and restarts the backend — all unattended at 03:00.

### Key Paths

| Path | Node | Contents |
|------|------|----------|
| `/opt/raphael-tts/` | pi4-worker-01, thinkpad-p53 | Models, refs, output, scripts |
| `/opt/piper/` | thinkpad-p53 | Venv, voices, `server.py` |
| `/opt/gpt-sovits/` | orin-nano | Repo, venv, custom weights |
| `/opt/raphael-multimodal/tts/` | orin-nano | FastAPI adapter (`server.py`) |
| `/opt/raphael-tts-dataset/` | orin-nano | Training data, isolated clips, eval state |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 05:56 AM EST.*
