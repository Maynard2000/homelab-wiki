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

A lightweight Python server using `ThreadingHTTPServer` that loads the ONNX model into memory at startup. It accepts text input, converts it to phoneme IDs via **espeak-ng**, runs inference through **onnxruntime** (with CUDA GPU acceleration when available, falling back to CPU), and returns raw PCM audio. A `/health` endpoint is exposed on **port 8880** for readiness checks. The model path and config path are hardcoded to `/opt/piper/voices/en_US-amy-medium.onnx` and its companion `.json` file.

### Voice Training Pipeline (z170n)

Deployed to `/opt/raphael-train/` with its own Python venv. It downloads a pre-trained checkpoint (epoch 1999, step 164000) from HuggingFace (`rhasppy/piper-checkpoints`) and fine-tunes the model on custom audio data using the Piper training framework with Lightning. The output is a `.ckpt` file ready for ONNX export.

### Model Export & Migration (`migrate-raphael-voice.yml`)

This playbook performs a three-host orchestration:

1. **thinkpad-p53** — Finds the newest Lightning `.ckpt` file (excluding the base `amy-medium-base.ckpt`), exports it to `raphael.onnx` using `piper.train.export_onnx`, copies the config alongside it, and fetches both files to the Ansible control node at `/tmp/raphael-voice/`. It then stops and disables the legacy `raphael-tts` service on that host.
2. **agx-orin** — Receives `raphael.onnx` and `raphael.onnx.json` into `/opt/raphael-multimodal/tts/voices/`, restarts the `raphael-tts` systemd service, and polls `http://localhost:8880/health` (up to 5 retries, 1-second delay) until a 200 response confirms the voice is live.
3. **pi4-worker-01** — Stops and disables the legacy `raphael-tts` service (with `ignore_unreachable: true` so the playbook doesn't fail if the Pi is offline).

### Reference Audio Extractor (`extract_ref.sh`)

A Bash script deployed to Alpine-based nodes. It uses `yt-dlp` to download a specific section (`09:52–10:11`) of a YouTube video, extracts audio as WAV, then applies `ffmpeg` filtering: highpass at 120 Hz, lowpass at 8000 Hz, and loudness normalization (`I=-16, TP=-1.0, LRA=11`). The output is a clean mono 22050 Hz reference clip saved to `/opt/raphael-tts/refs/raphael_ref_predator.wav`.

### Synthesis Wrapper (`raphael_speak.py`)

A Python CLI script deployed alongside the server on Alpine nodes. It provides on-device text-to-speech using native `py3-onnxruntime` and `espeak-ng` without requiring a full HTTP server—useful for lightweight or edge deployments.

---

## 3. How It Is Deployed & Wired Together

### Deployment Playbooks

| Playbook | Target Host | Package Manager | Key Actions |
|----------|-------------|-----------------|-------------|
| `deploy_raphael_tts_alpine.yml` | pi4-worker-01 | `apk` | Installs `py3-onnxruntime`, `py3-numpy`, `espeak-ng`, `ffmpeg`, `yt-dlp`; creates directory tree; downloads voice model; deploys `extract_ref.sh` and `raphael_speak.py` |
| `deploy_raphael_tts_ubuntu.yml` | thinkpad-p53 | `apt` | Installs `python3-venv`, `python3-pip`, `espeak-ng`, `ffmpeg`, `yt-dlp`; creates venv with `onnxruntime-gpu`; downloads voice model; deploys `server.py` |
| `deploy_raphael_train_z170n.yml` | z170n | `apt` | Sets up training venv at `/opt/raphael-train/.venv`; downloads pre-trained checkpoint from HuggingFace |
| `migrate-raphael-voice.yml` | thinkpad-p53 → agx-orin → pi4-worker-01 | — | Exports fine-tuned ONNX, distributes to agx-orin, retires legacy services |
| `deploy_tts.yml` | pi4-worker-01 | raw shell | Updates voice synthesis tuning in-place and restarts the service |

### Ports & Endpoints

| Service | Port | Endpoint | Protocol |
|---------|------|----------|----------|
| TTS HTTP Server | **8880** | `/health` | HTTP GET (readiness probe) |
| TTS HTTP Server | **8880** | `/` (POST) | HTTP POST with text body → PCM audio response |

### Data Flow

```
┌─────────────┐    .ckpt     ┌──────────────┐   .onnx + .json   ┌──────────┐
│   z170n     │──────────────▶ thinkpad-p53 │────────────────────▶│ agx-orin │
│  (training) │              │  (export)    │  via Ansible fetch  │ (serving)│
└─────────────┘              └──────────────┘  + copy             └──────────┘
                                                                          │
                                                                          │ systemd restart
                                                                          ▼
                                                                   port 8880 /health
```

### Systemd & Service Management

The `raphael-tts` systemd unit is the single control point for the TTS service across all nodes. Ansible manages its lifecycle:

- **Restart** on agx-orin after deploying a new voice model.
- **Stop and disable** on thinkpad-p53 and pi4-worker-01 when retiring legacy services during migration.

### URL Encoding Strategy

All external download URLs (HuggingFace models, YouTube clips) are stored as **base64-encoded strings** in playbook variables (e.g., `onnx_url_b64`, `json_url_b64`, `yt_url_b64`). This prevents clipboard/terminal path stripping issues during manual intervention and keeps secrets-like URLs out of plain text in logs.

### Directory Layout (per node)

```
/opt/raphael-tts/
├── models/          # ONNX voice models
├── refs/            # Reference audio clips
├── output/          # Synthesized audio output
└── scripts/         # raphael_speak.py, extract_ref.sh

/opt/piper/
├── voices/          # en_US-amy-medium.onnx + .json
├── venv/            # Python venv (Ubuntu nodes)
└── server.py        # TTS HTTP server
```

This architecture ensures that any node can serve TTS independently, while the central training and export pipeline on z170n and thinkpad-p53 keeps the voice quality improving over time—all orchestrated through idempotent Ansible playbooks with no manual SSH required.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 12:15 UTC.*
