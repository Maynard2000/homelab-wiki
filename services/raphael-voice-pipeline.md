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

A CLI script deployed to Alpine-based Pi nodes that invokes the same ONNX model locally—no HTTP server required. It uses `espeak-ng` for phonemization and `onnxruntime` for inference, writing output audio to disk or piping to a speaker.

### Reference Audio Extractor (`extract_ref.sh`)

A Bash script that uses `yt-dlp` to download a specific time segment (`09:52–10:11`) from a YouTube video, then applies `ffmpeg` filtering (highpass 120 Hz, lowpass 8 kHz, loudness normalization to −16 LUFS) to produce a clean mono 22050 Hz reference clip at `/opt/raphael-tts/refs/raphael_ref_predator.wav`. This clip serves as the speaker reference for voice cloning/fine-tuning.

### Training Pipeline (z170n)

Deployed via `deploy_raphael_train_z170n.yml`, this sets up an isolated Python venv at `/opt/raphael-train/.venv/` and downloads a pretrained Lightning checkpoint (`epoch=1999-step=164000.ckpt`) from HuggingFace. The GTX 1080 Ti provides CUDA acceleration for fine-tuning the voice model on the extracted reference audio.

### Model Export & Migration (`migrate-raphael-voice.yml`)

A two-phase playbook that: (1) finds the newest `.ckpt` file on thinkpad-p53, exports it to ONNX format via `piper.train.export_onnx`, and fetches the artifacts to the Ansible control node at `/tmp/raphael-voice/`; (2) copies `raphael.onnx` and `raphael.onnx.json` to agx-orin at `/opt/raphael-multimodal/tts/voices/`, restarts the `raphael-tts` systemd service, and verifies health via `http://localhost:8880/health` with retries.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbook Map

| Playbook | Target Host(s) | Role |
|----------|---------------|------|
| `deploy_raphael_tts_alpine.yml` | pi4-worker-01 | Installs native Alpine packages (`py3-onnxruntime`, `espeak-ng`, `ffmpeg`, `yt-dlp`), downloads voice model, deploys scripts |
| `deploy_raphael_tts_ubuntu.yml` | thinkpad-p53 | Installs apt dependencies, creates Python venv with `onnxruntime-gpu`, deploys `server.py` HTTP server |
| `deploy_raphael_train_z170n.yml` | z170n | Sets up training venv, downloads pretrained checkpoint |
| `migrate-raphael-voice.yml` | thinkpad-p53 → agx-orin | Exports fine-tuned checkpoint to ONNX, deploys to AGX Orin, restarts service, verifies health |
| `deploy_tts.yml` | pi4-worker-01 | Quick-update playbook that rewrites `server.py` in-place and restarts the service |

### Data Flow

```
┌─────────────┐    yt-dlp + ffmpeg     ┌──────────────────┐
│  YouTube    │ ──────────────────────▶│  pi4-worker-01   │
│  (ref clip) │   extract_ref.sh       │  /refs/*.wav     │
└─────────────┘                        └────────┬─────────┘
                                               │ reference audio
                                               ▼
┌─────────────┐   Lightning .ckpt      ┌──────────────────┐
│  z170n      │ ◀── fine-tune ──────── │  thinkpad-p53    │
│  GTX 1080 Ti│                        │  export_onnx     │
└─────────────┘                        └────────┬─────────┘
                                               │ raphael.onnx
                                               ▼
                                      ┌──────────────────┐
                                      │  agx-orin        │
                                      │  :8880/health    │
                                      │  raphael-tts     │
                                      └──────────────────┘
```

### Ports & Service Management

- **Port 8880** — TTS HTTP API on all nodes running `server.py` or the `raphael-tts` systemd unit.
- **Systemd unit `raphael-tts`** — Manages the long-running TTS process. Ansible restarts it after model updates and verifies via the `/health` endpoint (5 retries, 1-second delay, expects HTTP 200).
- **Privilege escalation** — Alpine nodes use `doas` or `sudo` (detected at runtime); Ubuntu/AGX nodes use `become: true` (sudo).

### Key Design Decisions

- **Base64-encoded URLs** in playbook variables prevent clipboard/terminal path stripping during copy-paste.
- **Platform-specific playbooks** (Alpine vs. Ubuntu) handle fundamentally different package managers and runtime availability—Alpine uses native `apk` packages with zero C++ compilation, while Ubuntu uses a Python venv with `onnxruntime-gpu` for CUDA acceleration.
- **Idempotent model downloads** — the `creates:` argument on download tasks ensures models are only fetched if missing.
- **Legacy retirement** — the migration playbook explicitly stops and disables old `raphael-tts` services on decommissioned nodes (thinkpad-p53, pi4-worker-01) after the new voice is live on agx-orin.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 12:06 PM EST.*
