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

A CLI script deployed to Alpine-based nodes (pi4-worker-01) that provides direct on-device text-to-speech without requiring the HTTP server. It uses the same espeak-ng → phoneme ID → ONNX inference pipeline but outputs audio directly to a file or stdout.

### Reference Audio Extractor (`extract_ref.sh`)

A bash script that downloads a specific time segment (`09:52–10:11`) from a YouTube video using `yt-dlp`, then cleans it with `ffmpeg` (highpass at 120 Hz, lowpass at 8 kHz, loudness normalization to −16 LUFS). The output is a mono 22050 Hz WAV file saved as `raphael_ref_predator.wav`—this serves as the reference voice clip for training.

### Training Pipeline (z170n)

Deployed via `deploy_raphael_train_z170n.yml`, this sets up an isolated Python venv at `/opt/raphael-train/.venv/` and downloads a pre-trained Lightning checkpoint (epoch 1999, step 164000) from HuggingFace (`rhasppy/piper-checkpoints`). The GTX 1080 Ti provides CUDA acceleration for fine-tuning the voice model on the reference dataset.

### Voice Migration & Export (`migrate-raphael-voice.yml`)

This playbook handles the full lifecycle from checkpoint to deployment: it finds the latest `.ckpt` file on thinkpad-p53, exports it to ONNX format using `piper.train.export_onnx`, fetches the artifacts to the Ansible control node (`/tmp/raphael-voice/`), then pushes them to agx-orin at `/opt/raphael-multimodal/tts/voices/`. After deployment, it restarts the `raphael-tts` systemd service and polls `/health` until it returns HTTP 200.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbook Map

| Playbook | Target Host(s) | Role |
|----------|---------------|------|
| `deploy_raphael_tts_alpine.yml` | pi4-worker-01 | Installs native Alpine packages (`py3-onnxruntime`, `espeak-ng`, `ffmpeg`, `yt-dlp`), downloads voice model, deploys scripts |
| `deploy_raphael_tts_ubuntu.yml` | thinkpad-p53 | Installs apt dependencies, creates Python venv with `onnxruntime-gpu`, deploys HTTP server |
| `deploy_raphael_train_z170n.yml` | z170n | Sets up training venv, downloads checkpoint, prepares GPU training environment |
| `migrate-raphael-voice.yml` | thinkpad-p53 → agx-orin | Exports fine-tuned checkpoint to ONNX, deploys to AGX Orin, verifies health |
| `deploy_tts.yml` | pi4-worker-01 | Quick-update playbook that rewrites `server.py` and restarts the service |

### Data Flow

```
┌─────────────┐    yt-dlp + ffmpeg     ┌──────────────────┐
│  YouTube    │ ──────────────────────▶│  Reference WAV   │
└─────────────┘   extract_ref.sh       │  (pi4-worker-01) │
                                       └────────┬─────────┘
                                                │ dataset
                                                ▼
                                       ┌──────────────────┐
                                       │  z170n (GTX 1080)│
                                       │  Fine-tune .ckpt │
                                       └────────┬─────────┘
                                                │ checkpoint
                                                ▼
                                       ┌──────────────────┐
                                       │  thinkpad-p53    │
                                       │  Export → ONNX   │
                                       └────────┬─────────┘
                                                │ raphael.onnx
                                                ▼
                                       ┌──────────────────┐
                                       │  agx-orin        │
                                       │  raphael-tts     │
                                       │  :8880/health    │
                                       └──────────────────┘
```

### Key Ports & Endpoints

- **Port 8880** – TTS HTTP server on all nodes running `server.py`. The `/health` endpoint returns JSON with model status and is used by Ansible's `uri` module for deployment verification (5 retries, 1-second delay).

### Systemd Integration

The `raphael-tts` systemd unit is managed across agx-orin, pi4-worker-01, and thinkpad-p53. The migration playbook explicitly stops and disables the legacy service on thinkpad-p53 and pi4-worker-01 after the fine-tuned voice is promoted to agx-orin, consolidating inference onto the AGX Orin.

### URL Encoding Strategy

All external download URLs (HuggingFace models, YouTube videos) are stored as **base64-encoded strings** in playbook variables (e.g., `onnx_url_b64`, `yt_url_b64`). This prevents clipboard/terminal path stripping issues during manual intervention and keeps sensitive or long URLs intact within YAML.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 19:38 UTC.*
