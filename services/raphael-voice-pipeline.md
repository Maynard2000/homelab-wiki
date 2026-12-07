# Raphael Voice Pipeline – End-to-End Voice Orchestration

## Overview

The Raphael Voice Pipeline is a multi-node, Ansible-driven system that trains, fine-tunes, exports, and deploys a custom neural TTS (text-to-speech) voice for the homelab assistant. It leverages the **Piper** TTS framework and **ONNX Runtime** to produce speech synthesis across heterogeneous hardware—Raspberry Pi 4, Lenovo ThinkPad P53, a z170n workstation with GTX 1080 Ti, and an NVIDIA AGX Orin. The pipeline is fully automated via Ansible playbooks stored in `homelab-iac`.

---

## 1. What Is Installed & Configured

| Component | Location | Host(s) | Purpose |
|-----------|----------|---------|---------|
| Piper voice model (`en_US-amy-medium.onnx` + `.json`) | `/opt/piper/voices/` or `/opt/raphael-tts/models/` | pi4-worker-01, thinkpad-p53 | Base ONNX neural voice model downloaded from HuggingFace (`rhasppy/piper-voices`) |
| Fine-tuned `raphael.onnx` + `raphael.onnx.json` | `/opt/raphael-multimodal/tts/voices/` | agx-orin | Custom-trained voice exported from Lightning checkpoint |
| TTS HTTP server (`server.py`) | `/opt/piper/server.py` | thinkpad-p53, pi4-worker-01 | Python HTTP API serving synthesized audio on port **8880** |
| Synthesis wrapper (`raphael_speak.py`) | `/opt/raphael-tts/scripts/` | pi4-worker-01 | CLI script for on-device text-to-speech |
| Reference audio extractor (`extract_ref.sh`) | `/opt/raphael-tts/scripts/` | pi4-worker-01 | Pulls and cleans a reference voice clip from YouTube |
| Training pipeline | `/opt/raphael-train/` | z170n | Fine-tunes the voice model on a GPU (GTX 1080 Ti) |
| Systemd unit `raphael-tts` | Managed via Ansible | agx-orin, pi4-worker-01, thinkpad-p53 | Keeps the TTS service running |
| Python venv (`onnxruntime-gpu`, `numpy`) | `/opt/piper/venv/` | thinkpad-p53 | GPU-accelerated inference environment |
| Training venv | `/opt/raphael-train/.venv/` | z170n | Isolated Python environment for model training |

---

## 2. What Each Service/Component Does

### TTS HTTP Server (`server.py`)

A lightweight Python server using `ThreadingHTTPServer` that loads the ONNX model into memory at startup. It accepts text input, converts it to phoneme IDs via **espeak-ng**, runs inference through **onnxruntime** (with CUDA GPU acceleration when available, falling back to CPU), and returns raw PCM audio. A `/health` endpoint is exposed on **port 8880** for readiness checks. The model path and config path are hardcoded to `/opt/piper/voices/en_US-amy-medium.onnx` and its corresponding `.json` config.

### Synthesis Wrapper (`raphael_speak.py`)

A command-line Python script deployed to Alpine-based nodes (pi4-worker-01). It provides a simple interface: pass text, get audio output. It uses the same espeak-ng → phoneme ID → ONNX inference pipeline as the HTTP server but runs as a one-shot CLI invocation rather than a persistent service.

### Reference Audio Extractor (`extract_ref.sh`)

A Bash script that downloads a specific time segment (`09:52–10:11`) from a YouTube video using `yt-dlp`, then cleans the audio with `ffmpeg`—applying highpass/lowpass filtering and loudness normalization (`loudnorm=I=-16:TP=-1.0:LRA=11`)—to produce a clean mono 22050 Hz reference clip at `/opt/raphael-tts/refs/raphael_ref_predator.wav`. This reference clip feeds the voice cloning/fine-tuning process.

### Training Pipeline (z170n)

Deployed via `deploy_raphael_train_z170n.yml`, this sets up an isolated Python venv at `/opt/raphael-train/.venv/` and downloads a pre-trained Lightning checkpoint (`epoch=1999-step=164000.ckpt`) from HuggingFace (`rhasppy/piper-checkpoints`). The GTX 1080 Ti provides CUDA acceleration for fine-tuning the voice model on the reference audio dataset.

### Model Export & Migration (`migrate-raphael-voice.yml`)

A multi-host playbook that orchestrates the full lifecycle:

1. **Export** – Finds the newest `.ckpt` file on thinkpad-p53, runs `piper.train.export_onnx` to convert it to `raphael.onnx`, and pairs it with the training config as `raphael.onnx.json`.
2. **Deploy** – Copies the exported model to agx-orin at `/opt/raphael-multimodal/tts/voices/`, restarts the `raphael-tts` systemd service, and polls `/health` until it returns HTTP 200.
3. **Retire** – Stops and disables legacy `raphael-tts` services on thinkpad-p53 and pi4-worker-01 to consolidate inference on the AGX Orin.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbook Map

| Playbook | Target Host(s) | Role |
|----------|---------------|------|
| `deploy_raphael_tts_alpine.yml` | pi4-worker-01 | Installs native Alpine packages (`py3-onnxruntime`, `espeak-ng`, `ffmpeg`, `yt-dlp`), downloads the base voice model, deploys `raphael_speak.py` and `extract_ref.sh` |
| `deploy_raphael_tts_ubuntu.yml` | thinkpad-p53 | Installs apt dependencies, creates a Python venv with `onnxruntime-gpu`, downloads the voice model, deploys `server.py` |
| `deploy_raphael_train_z170n.yml` | z170n | Sets up training venv, downloads Lightning checkpoint, prepares dataset |
| `migrate-raphael-voice.yml` | thinkpad-p53 → agx-orin → pi4-worker-01 | Exports fine-tuned ONNX, deploys to AGX Orin, retires legacy services |
| `deploy_tts.yml` | pi4-worker-01 | Quick-update playbook that rewrites `server.py` in-place and restarts the service |

### Data Flow

```
┌─────────────┐   checkpoint    ┌──────────────┐   .ckpt export    ┌─────────────┐
│   z170n     │ ──────────────► │ thinkpad-p53 │ ────────────────► │  agx-orin   │
│  (training) │                 │  (export)    │                    │ (inference) │
└─────────────┘                 └──────────────┘                    └─────────────┘
       │                                │                                   │
  fine-tune on                  export_onnx →                      raphael-tts
  reference audio               raphael.onnx                       systemd unit
  (GTX 1080 Ti)                + raphael.onnx.json                port 8880
```

### Ports & Service Management

- **Port 8880** – The TTS HTTP server listens here on all nodes running `server.py`. The `/health` endpoint returns JSON status for readiness verification.
- **Systemd unit `raphael-tts`** – Manages the lifecycle of the TTS server. Ansible tasks use `ansible.builtin.systemd` to restart or stop/disable it during migrations.
- **Health verification** – After deployment, the migration playbook polls `http://localhost:8880/health` with retries (5 attempts, 1-second delay) until it receives HTTP 200, confirming the model loaded successfully.

### Dependency Strategy

The pipeline uses two distinct installation strategies based on the target OS:

- **Alpine (pi4-worker-01):** Native `apk` packages (`py3-onnxruntime`, `py3-numpy`, `espeak-ng`)—zero C++ compilation required, keeping the Pi's limited resources free.
- **Ubuntu (thinkpad-p53):** A Python virtual environment with `pip`-installed `onnxruntime-gpu` for CUDA-accelerated inference, plus system packages via `apt`.

All URLs in playbooks are base64-encoded to prevent clipboard/terminal path stripping during manual intervention.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 10:56 PM EST.*
