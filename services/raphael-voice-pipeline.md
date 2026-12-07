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

A lightweight Python server using `ThreadingHTTPServer` that loads the ONNX model into memory at startup. It accepts text input, converts it to phoneme IDs via **espeak-ng**, runs inference through **onnxruntime** (with CUDA GPU acceleration when available, falling back to CPU), and returns raw PCM audio. A `/health` endpoint is exposed on **port 8880** for readiness checks. The model path and config path are hardcoded to `/opt/piper/voices/en_US-amy-medium.onnx` and its companion `.json` config.

### Synthesis Wrapper (`raphael_speak.py`)

A command-line Python script deployed to Alpine-based nodes (pi4-worker-01). It provides a simple interface for on-device text-to-speech without requiring the full HTTP server, using the same espeak-ng → phoneme ID → ONNX inference chain.

### Reference Audio Extractor (`extract_ref.sh`)

A Bash script that uses `yt-dlp` to download a specific section (09:52–10:11) from a YouTube video, then applies ffmpeg post-processing: highpass at 120 Hz, lowpass at 8 kHz, and loudness normalization (I=-16, TP=-1.0, LRA=11). The output is a clean mono WAV at 22050 Hz saved to `/opt/raphael-tts/refs/raphael_ref_predator.wav`. This reference clip serves as the target voice for fine-tuning.

### Training Pipeline (z170n)

Deployed via `deploy_raphael_train_z170n.yml`, this playbook sets up a Python virtual environment at `/opt/raphael-train/.venv/` and downloads a pre-trained Lightning checkpoint (epoch=1999, step=164000) from HuggingFace (`rhasppy/piper-checkpoints`). The GTX 1080 Ti provides CUDA acceleration for the fine-tuning process.

### Model Export & Migration (`migrate-raphael-voice.yml`)

This playbook handles the full lifecycle from trained checkpoint to production deployment:

1. **Export** – Finds the newest `.ckpt` file on thinkpad-p53, runs `piper.train.export_onnx` to convert it to `raphael.onnx`
2. **Stage** – Fetches the exported model to `/tmp/raphael-voice/` on the Ansible control node
3. **Deploy** – Copies `raphael.onnx` and `raphael.onnx.json` to agx-orin at `/opt/raphael-multimodal/tts/voices/`
4. **Restart & Verify** – Restarts the `raphael-tts` systemd service on agx-orin and polls `http://localhost:8880/health` (up to 5 retries, 1s delay) until HTTP 200 is returned
5. **Retire** – Stops and disables legacy `raphael-tts` services on thinkpad-p53 and pi4-worker-01

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbook Map

| Playbook | Target Host(s) | Role |
|----------|---------------|------|
| `deploy_raphael_tts_alpine.yml` | pi4-worker-01 | Installs native Alpine packages (`py3-onnxruntime`, `py3-numpy`, `espeak-ng`, `ffmpeg`, `yt-dlp`), creates directory structure, downloads voice model, deploys `raphael_speak.py` and `extract_ref.sh` |
| `deploy_raphael_tts_ubuntu.yml` | thinkpad-p53 | Installs apt dependencies, creates Python venv with `onnxruntime-gpu`, downloads voice model, deploys `server.py` HTTP server |
| `deploy_raphael_train_z170n.yml` | z170n | Sets up training venv, downloads Lightning checkpoint, prepares fine-tuning environment |
| `migrate-raphael-voice.yml` | thinkpad-p53 → agx-orin | Exports fine-tuned checkpoint to ONNX, deploys to AGX Orin, verifies health, retires legacy services |
| `deploy_tts.yml` | pi4-worker-01 | Quick-update playbook that rewrites `server.py` in-place and restarts the service |

### Data Flow

```
┌─────────────┐    checkpoint     ┌──────────────┐    ONNX export     ┌──────────┐
│   z170n     │ ───────────────► │ thinkpad-p53 │ ──────────────────► │ agx-orin │
│ (training)  │                  │  (export)    │                     │ (serve)  │
└─────────────┘                  └──────────────┘                     └──────────┘
                                       │                                    │
                                       │ fetch to control node             │ port 8880
                                       ▼                                    ▼
                                 /tmp/raphael-voice/              /health endpoint
```

### Port & Service Details

- **Port 8880** – TTS HTTP API on all nodes running `server.py` or the `raphael-tts` systemd unit
- **Systemd unit `raphael-tts`** – Manages the TTS process lifecycle; restarted after model deployment, stopped/disabled on legacy nodes during migration
- **User context** – All services run as user `maynard` with appropriate ownership on `/opt/piper/` and `/opt/raphael-tts/`

### Key Design Decisions

- **Base64-encoded URLs** in playbook variables prevent clipboard/terminal path stripping during copy-paste operations
- **Platform-specific playbooks** (Alpine vs Ubuntu) account for different package managers (`apk` vs `apt`) and Python dependency strategies (native packages vs venv)
- **Idempotent model downloads** – The `creates:` argument on download tasks ensures models are only fetched if missing
- **Graceful retirement** – Legacy services are stopped with `failed_when: false` and `ignore_unreachable: true` to avoid blocking the pipeline if a node is offline

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 05:33 AM EST.*
