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

Installs heavy build and audio libraries (`cmake`, `build-essential`, `libopenblas-dev`, `ffmpeg`, `sox`, CUDA 12.6 libraries, cuDNN 9) via `apt`. Clones the GPT-SoVITS repository from GitHub. Sets up a Python venv at `/opt/gpt-sovits/venv`. Deploys a **FastAPI adapter** (`tts_adapter_server.py`) that replaces the existing Kokoro-compatible `server.py` in `/opt/raphael-multimodal/tts/`, backing up the original first. The adapter listens on **port 8880** and bridges incoming requests to the GPT-SoVITS backend on **port 9880**. Both `gpt-sovits-backend` and `raphael-tts` systemd services are reloaded and restarted.

### Fine-Tuning Pipeline (`finetune-gpt-sovits.yml`)

A one-shot playbook that:

1. **Stops** both `raphael-tts` and `gpt-sovits-backend` to free the Orin Nano's unified memory.
2. Copies `run_sage_finetune.py` to `/opt/raphael-tts-dataset/train_sage/`.
3. Runs dataset preparation and FP32 fine-tuning (SoVITS + GPT stages) with a 30-minute async timeout.
4. **Restarts** both services with the new weights.
5. Waits for port **9880** to open (up to 120 seconds).

### Autonomous Nightly Voice Optimizer (`nightly-tts-train.yml`)

Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`. Configures a **systemd oneshot service** (`raphael-tts-nightly-train.service`) triggered by a **daily 03:00 AM timer**. The optimizer script:

- Evaluates synthesis quality against reference clips.
- Retrains weights if quality drops below threshold.
- Writes `tts_infer.yaml` config pointing to new SoVITS weights (`prev_s1`, `prev_s2`).
- Restarts `gpt-sovits-backend` via `sudo systemctl restart` (passwordless sudoers rule scoped to only TTS services).
- Maintains state in `state.json` and history in `history.jsonl` under `/opt/raphael-tts-dataset/nightly_eval/`.

---

## 3. How It Is Deployed and Wired Together

### Playbook Inventory

| Playbook | Target Host | Trigger |
|----------|-------------|---------|
| `deploy_raphael_tts_alpine.yml` | pi4-worker-01 | Manual / inventory-driven |
| `deploy_raphael_tts_ubuntu.yml` | thinkpad-p53 | Manual / inventory-driven |
| `deploy-gpt-sovits.yml` | orin-nano | Manual / inventory-driven |
| `finetune-gpt-sovits.yml` | orin-nano | Manual (one-shot) |
| `nightly-tts-train.yml` | orin-nano | Manual deploy → systemd timer fires daily at 03:00 |

### Key Ports and Services

| Service | Port | Node | Protocol |
|---------|------|------|----------|
| GPT-SoVITS backend | 9880 | orin-nano | HTTP (internal) |
| GPT-SoVITS FastAPI adapter | 8880 | orin-nano | HTTP (external-facing) |
| Piper HTTP server | (default) | thinkpad-p53 | HTTP |

### Systemd Units on orin-nano

| Unit | Type | Purpose |
|------|------|---------|
| `gpt-sovits-backend` | service | Runs the GPT-SoVITS inference engine |
| `raphael-tts` | service | Runs the FastAPI adapter on port 8880 |
| `raphael-tts-nightly-train.service` | oneshot | Executes `autonomous_voice_optimizer.py` |
| `raphael-tts-nightly-train.timer` | timer | Fires daily at 03:00 AM |

### Data Flow

```
User Request → port 8880 (FastAPI adapter)
                    ↓
            GPT-SoVITS backend (port 9880)
                    ↓
            Synthesized audio returned

Nightly Timer (03:00) → autonomous_voice_optimizer.py
                    ↓
            Evaluate quality → retrain if needed
                    ↓
            Write new weights → update tts_infer.yaml
                    ↓
            Restart gpt-sovits-backend
```

### Directory Layout (orin-nano)

| Path | Contents |
|------|----------|
| `/opt/gpt-sovits/` | Engine root, venv, repo clone |
| `/opt/gpt-sovits/custom_weights/` | Fine-tuned model weights + backups |
| `/opt/raphael-multimodal/tts/` | FastAPI adapter (`server.py`) |
| `/opt/raphael-tts-dataset/isolated/` | Isolated audio stems |
| `/opt/raphael-tts-dataset/train_sage/` | Training scripts, wavs, optimizer |
| `/opt/raphael-tts-dataset/nightly_eval/` | State tracking, history logs |

### Security and Permissions

- All files owned by user `maynard`.
- Sudoers rule at `/etc/sudoers.d/raphael-tts-train` grants passwordless `systemctl` control **only** for `gpt-sovits-backend` and `raphael-tts` — no blanket sudo.
- CUDA `LD_LIBRARY_PATH` is set explicitly in both the systemd unit and the fine-tuning playbook to ensure the correct JetPack 6 wheels resolve on aarch64.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 16:06 UTC.*
