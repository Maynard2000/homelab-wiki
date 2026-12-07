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

Installs heavy build and audio libraries (`cmake`, `build-essential`, `libopenblas-dev`, `ffmpeg`, `sox`, CUDA 12.6 libraries, cuDNN 9) via `apt`. Clones the GPT-SoVITS repository from GitHub. Sets up a Python venv at `/opt/gpt-sovits/venv`. Then:

1. Backs up the original Kokoro `server.py` to `server.py.kokoro.bak`.
2. Replaces it with the **GPT-SoVITS FastAPI adapter** (`tts_adapter_server.py`) listening on port **8880**.
3. Reloads systemd and restarts both `gpt-sovits-backend` and `raphael-tts` services.

### Fine-Tuning Pipeline (`finetune-gpt-sovits.yml`)

A one-shot playbook that:

1. **Stops** `raphael-tts` and `gpt-sovits-backend` to free the Orin Nano's unified memory.
2. Copies `run_sage_finetune.py` into `/opt/raphael-tts-dataset/train_sage/`.
3. Runs dataset preparation and FP32 fine-tuning (SoVITS + GPT stages) with a 30-minute async timeout.
4. Restarts both services with the new weights.
5. Waits for GPT-SoVITS backend port **9880** to open (up to 120 s).

### Autonomous Nightly Optimizer (`nightly-tts-train.yml`)

Deploys `autonomous_voice_optimizer.py` and installs a **systemd oneshot service** (`raphael-tts-nightly-train.service`) triggered by a timer at **03:00 AM daily**. The optimizer script:

- Evaluates synthesized samples against quality metrics.
- If improved, promotes new weights and rewrites `tts_infer.yaml` with updated model paths.
- Restarts `gpt-sovits-backend` via `sudo systemctl` (passwordless sudoers rule scoped to only the two TTS services).

---

## 3. How It Is Deployed and Wired Together

### Playbook Inventory

| Playbook | Target Host | Key Actions |
|----------|-------------|-------------|
| `deploy_raphael_tts_alpine.yml` | pi4-worker-01 | `apk` install, model download, script deploy |
| `deploy_raphael_tts_ubuntu.yml` | thinkpad-p53 | `apt` install, venv + `onnxruntime-gpu`, HTTP server deploy |
| `deploy-gpt-sovits.yml` | orin-nano | CUDA libs, repo clone, adapter swap, service restart |
| `finetune-gpt-sovits.yml` | orin-nano | Stop services → train → restart → wait for port 9880 |
| `nightly-tts-train.yml` | orin-nano | Deploy optimizer script, install systemd timer |

### Ports and Services

| Service | Port | Node | Protocol |
|---------|------|------|----------|
| GPT-SoVITS backend (native) | 9880 | orin-nano | HTTP (internal) |
| GPT-SoVITS FastAPI adapter | 8880 | orin-nano | HTTP (Kokoro-compatible) |
| Piper HTTP server | (default) | thinkpad-p53 | HTTP |

### Systemd Units on orin-nano

| Unit | Type | Trigger |
|------|------|---------|
| `gpt-sovits-backend` | long-running | `multi-user.target` |
| `raphael-tts` | long-running | `multi-user.target` |
| `raphael-tts-nightly-train.service` | oneshot | Timer at 03:00 daily |

### Data Flow

```
User Request
    │
    ▼
raphael-tts (port 8880, FastAPI adapter)
    │
    ▼
gpt-sovits-backend (port 9880, native inference)
    │
    ▼
Synthesized audio returned
```

For the nightly optimizer, the flow is: timer fires → `autonomous_voice_optimizer.py` evaluates quality → if improved, rewrites `tts_infer.yaml` → restarts `gpt-sovits-backend` → new weights serve next requests.

### Key Paths on orin-nano

| Path | Contents |
|------|----------|
| `/opt/gpt-sovits/` | Engine root (repo, venv, custom weights) |
| `/opt/gpt-sovits/custom_weights/` | Promoted model checkpoints |
| `/opt/raphael-tts-dataset/train_sage/` | Training scripts and wavs |
| `/opt/raphael-tts-dataset/isolated/` | Isolated vocal stems |
| `/opt/raphael-multimodal/tts/` | FastAPI adapter (`server.py`) |
| `/etc/systemd/system/raphael-tts-nightly-train.service` | Nightly timer unit |
| `/etc/sudoers.d/raphael-tts-train` | Scoped NOPASSWD for systemctl |

### Security and Permissions

- All files owned by user `maynard`.
- Sudoers rule grants passwordless `systemctl start/stop/restart` **only** for `gpt-sovits-backend` and `raphael-tts` — no blanket sudo.
- Model URLs are base64-encoded in playbooks to prevent clipboard/terminal path stripping.
- The fine-tuning playbook runs as `become: false` (unprivileged) after setting `LD_LIBRARY_PATH` explicitly for CUDA library resolution.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 03:48 AM EST.*
