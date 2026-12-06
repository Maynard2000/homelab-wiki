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

This node serves as the primary low-latency TTS endpoint for everyday speech tasks.

### GPT-SoVITS v2/v3 Engine (`deploy-gpt-sovits.yml`)

Targets **orin-nano**. Installs heavy build and audio libraries (`cmake`, `build-essential`, `libopenblas-dev`, `ffmpeg`, `sox`, CUDA 12.6 libraries, cuDNN 9). Clones the GPT-SoVITS repository from GitHub, sets up a Python venv at `/opt/gpt-sovits/venv`, and installs Jetson-specific wheels from the `jp6-cu126` release. Deploys a **FastAPI adapter** (`tts_adapter_server.py`) that replaces the existing Kokoro-compatible `server.py` in `/opt/raphael-multimodal/tts/`, backing up the original as `server.py.kokoro.bak`. The adapter listens on **port 8880** and translates incoming requests into GPT-SoVITS inference calls. Two systemd units are managed: `gpt-sovits-backend` (the core inference engine on port **9880**) and `raphael-tts` (the adapter layer).

### Fine-Tuning Pipeline (`finetune-gpt-sovits.yml`)

A one-shot playbook that stops both inference services to free the Orin Nano's unified memory, copies `run_sage_finetune.py` into `/opt/raphael-tts-dataset/train_sage/`, and runs dataset preparation followed by FP32 fine-tuning of both the SoVITS and GPT components. After training completes, it restarts both services and waits for port 9880 to become available (120-second timeout).

### Autonomous Nightly Voice Optimizer (`nightly-tts-train.yml`)

Deploys `autonomous_voice_optimizer.py` to orin-nano and installs a **systemd oneshot service** (`raphael-tts-nightly-train.service`) triggered by a timer at **03:00 AM daily**. The optimizer script evaluates current synthesis quality, decides whether retraining would improve output, and if so, runs the fine-tuning loop autonomously. It uses a state file (`state.json`) and history log (`history.jsonl`) in `/opt/raphael-tts-dataset/nightly_eval/` to track decisions. A sudoers rule grants the `maynard` user passwordless `systemctl` control over only the two TTS services, allowing the optimizer to stop/start/restart them without interactive authentication.

---

## 3. How It Is Deployed and Wired Together

### Playbook Inventory

| Playbook | Target Host | Key Actions |
|----------|-------------|-------------|
| `deploy_raphael_tts_alpine.yml` | pi4-worker-01 | `apk` install, model download, script deploy |
| `deploy_raphael_tts_ubuntu.yml` | thinkpad-p53 | `apt` install, venv + `onnxruntime-gpu`, HTTP server deploy |
| `deploy-gpt-sovits.yml` | orin-nano | Full engine build, adapter swap, systemd restart |
| `finetune-gpt-sovits.yml` | orin-nano | Stop services → train → restart → wait for port 9880 |
| `nightly-tts-train.yml` | orin-nano | Deploy optimizer, sudoers rule, systemd timer at 03:00 |

### Ports and Services

| Service | Port | Node | Protocol |
|---------|------|------|----------|
| GPT-SoVITS backend | 9880 | orin-nano | HTTP (internal) |
| GPT-SoVITS FastAPI adapter (`raphael-tts`) | 8880 | orin-nano | HTTP (external-facing) |
| Piper HTTP server | (default `ThreadingHTTPServer`) | thinkpad-p53 | HTTP |

### Systemd Units on orin-nano

| Unit | Type | Purpose |
|------|------|---------|
| `gpt-sovits-backend` | service | Core GPT-SoVITS inference on port 9880 |
| `raphael-tts` | service | FastAPI adapter on port 8880 |
| `raphael-tts-nightly-train.service` | oneshot | Runs `autonomous_voice_optimizer.py` |
| `raphael-tts-nightly-train.timer` | timer | Triggers the oneshot at 03:00 daily |

### Data Flow

```
Client Request
       │
       ▼
┌─────────────────────┐
│  raphael-tts :8880  │  (FastAPI adapter, orin-nano)
│  Kokoro-compatible  │
└────────┬────────────┘
         │ internal HTTP
         ▼
┌─────────────────────┐
│ gpt-sovits-backend  │
│       :9880         │  (GPT-SoVITS v2/v3 inference, orin-nano)
└─────────────────────┘

OR (lightweight path):

Client Request
       │
       ▼
┌─────────────────────┐
│  Piper server.py    │  (thinkpad-p53, CUDA-accelerated)
│  espeak-ng phonemes │
│  ONNX inference     │
└─────────────────────┘
```

### Key Directory Layouts

| Path | Node | Contents |
|------|------|----------|
| `/opt/raphael-tts/` | pi4-worker-01 | Models, refs, output, scripts |
| `/opt/piper/` | thinkpad-p53 | `venv/`, `voices/`, `server.py` |
| `/opt/gpt-sovits/` | orin-nano | `repo/`, `venv/`, `custom_weights/` |
| `/opt/raphael-multimodal/tts/` | orin-nano | Adapter `server.py` (port 8880) |
| `/opt/raphael-tts-dataset/` | orin-nano | `isolated/`, `train_sage/`, `nightly_eval/` |

### Nightly Optimizer Loop

1. Timer fires at 03:00 → `raphael-tts-nightly-train.service` runs.
2. `autonomous_voice_optimizer.py` evaluates synthesis quality against stored state.
3. If retraining is warranted, it stops services via `sudo systemctl`, runs fine-tuning, promotes new weights from `/opt/gpt-sovits/custom_weights/`, updates `tts_infer.yaml`, and restarts `gpt-sovits-backend`.
4. A 15-second sleep allows the backend to reload before the adapter resumes serving.

This architecture gives the homelab three tiers of TTS capability — from instant CPU-only Alpine synthesis to nightly-improving voice clones — all managed declaratively through Ansible with zero manual intervention on the nodes themselves.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 21:58 UTC.*
