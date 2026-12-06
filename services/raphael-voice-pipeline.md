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

A lightweight Python server using `ThreadingHTTPServer` that loads the ONNX model into memory at startup. It accepts text input, converts it to phoneme IDs via **espeak-ng**, runs inference through **onnxruntime** (with CUDA GPU acceleration when available, falling back to CPU), and returns raw PCM audio. A `/health` endpoint is exposed on **port 8880** for readiness checks. The model path and config path are hardcoded to `/opt/piper/voices/en_US-amy-medium.onnx` and its companion `.json`.

### Synthesis Wrapper (`raphael_speak.py`)

A command-line Python script deployed to Alpine-based nodes (pi4-worker-01). It performs the same espeak-ng → phoneme-ID → ONNX inference pipeline as the HTTP server but outputs audio directly to a file or stdout, suitable for local playback without a network server.

### Reference Audio Extractor (`extract_ref.sh`)

A Bash script that uses `yt-dlp` to download a specific time segment (`09:52–10:11`) from a YouTube video, then applies `ffmpeg` post-processing—highpass at 120 Hz, lowpass at 8 kHz, loudness normalization to −16 LUFS—to produce a clean mono 22050 Hz WAV reference clip (`raphael_ref_predator.wav`). This clip serves as the target voice for fine-tuning.

### Training Pipeline (z170n)

Deployed via `deploy_raphael_train_z170n.yml`, this playbook sets up an isolated Python venv at `/opt/raphael-train/.venv/`, downloads a pre-trained Lightning checkpoint (`epoch=1999-step=164000.ckpt`) from HuggingFace, and prepares the environment for fine-tuning on the GTX 1080 Ti.

### Model Export & Migration (`migrate-raphael-voice.yml`)

A two-stage playbook that: (1) finds the newest `.ckpt` file on thinkpad-p53, exports it to ONNX format via `piper.train.export_onnx`, and fetches the result to the Ansible control node; (2) copies `raphael.onnx` and `raphael.onnx.json` to agx-orin, restarts the `raphael-tts` systemd service, and verifies health via `http://localhost:8880/health` with retry logic.

---

## 3. How It Is Deployed & Wired Together

### Playbook Inventory

| Playbook | Target Host | Role |
|----------|-------------|------|
| `deploy_raphael_tts_alpine.yml` | pi4-worker-01 | Installs native Alpine packages (`py3-onnxruntime`, `espeak-ng`, `ffmpeg`, `yt-dlp`), downloads voice model, deploys `raphael_speak.py` and `extract_ref.sh` |
| `deploy_raphael_tts_ubuntu.yml` | thinkpad-p53 | Installs apt packages, creates Python venv with `onnxruntime-gpu`, downloads voice model, deploys `server.py` HTTP server |
| `deploy_raphael_train_z170n.yml` | z170n | Sets up training venv, downloads Lightning checkpoint, prepares GPU training environment |
| `migrate-raphael-voice.yml` | thinkpad-p53 → agx-orin | Exports fine-tuned checkpoint to ONNX, deploys to AGX Orin, restarts service, verifies health |
| `deploy_tts.yml` | pi4-worker-01 | Quick-update playbook that rewrites `server.py` in-place and restarts the service |

### Data Flow

```
[YouTube Reference Audio]
        │
        ▼ (yt-dlp + ffmpeg)
[raphael_ref_predator.wav] ──► [Training on z170n / GTX 1080 Ti]
                                        │
                                        ▼ (Lightning .ckpt)
[thinkpad-p53: export_onnx] ──► [raphael.onnx + .json]
                                        │
                                        ▼ (Ansible copy)
[agx-orin: /opt/raphael-multimodal/tts/voices/]
                                        │
                                        ▼ (systemd restart)
[raphael-tts service on :8880] ◄── HTTP requests
```

### Port & Service Details

- **Port 8880**: All TTS HTTP endpoints (`/health`, synthesis). Verified post-deploy via `ansible.builtin.uri` with 5 retries and 1-second delay.
- **Systemd unit `raphael-tts`**: Present on agx-orin, pi4-worker-01, and thinkpad-p53. The migration playbook explicitly stops/disables it on legacy nodes (thinkpad-p53, pi4-worker-01) after deploying the fine-tuned voice to agx-orin.
- **Ownership**: All files owned by user `maynard` with mode `0644` (model files) or `0755` (scripts/directories).

### Deployment Strategy

URLs are base64-encoded in playbook variables to prevent clipboard/terminal path stripping. The Alpine playbook uses `apk` for native packages (zero C++ compilation), while the Ubuntu playbook uses `apt` plus a Python venv for GPU-accelerated `onnxruntime-gpu`. Model downloads use `creates:` guards to ensure idempotency—files are only fetched if not already present.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 13:46 UTC.*
