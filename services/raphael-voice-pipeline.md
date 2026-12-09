# Raphael Voice Pipeline – End-to-End Voice Orchestration

## Overview

The Raphael Voice Pipeline is a multi-node, Ansible-driven system that trains, fine-tunes, exports, and deploys a custom neural TTS (text-to-speech) voice for the homelab assistant. It leverages the **Piper** TTS framework, **ONNX Runtime**, and **Kokoro** to produce speech synthesis across heterogeneous hardware. The pipeline is fully automated via Ansible playbooks stored in `homelab-iac`.

---

## 1. What Is Installed & Configured

| Node | Role |
|------|------|
| `thinkpad-p53` | Training, export, TTS HTTP server |
| `agx-orin` | Kokoro TTS, fine-tuned voice, STT sidecar |
| `pi4-worker-01` | Lightweight CLI synthesis (Alpine) |

### Installed Components by Node

**`thinkpad-p53`** (Ubuntu – `deploy_raphael_tts_ubuntu.yml`)
- Piper base voice model (`en_US-amy-medium.onnx` + `.json`) in `/opt/piper/voices/`
- Python venv at `/opt/piper/venv` with `onnxruntime-gpu`, `numpy`
- TTS HTTP server (`/opt/piper/server.py`) on port **8880**
- Training pipeline (PyTorch Lightning) under `/opt/piper/piper-repo/`
- Export directory `/opt/raphael-tts/exported/`

**`agx-orin`** (Jetson – `deploy-orin-kokoro.yml`, `deploy-orin-multimodal.yml`)
- Kokoro TTS engine with DSP post-processing (`apply_raphael_dsp`)
- Fine-tuned `raphael.onnx` + `.json` in `/opt/raphael-multimodal/tts/voices/`
- TTS HTTP server on port **8880** (Kokoro-backed)
- Systemd unit `raphael-tts` – keeps TTS service running
- Systemd unit `raphael-stt` – faster-whisper STT sidecar (user: `maynard`)

**`pi4-worker-01`** (Alpine – `deploy_raphael_tts_alpine.yml`)
- Native Alpine packages: `py3-onnxruntime`, `py3-numpy`, `espeak-ng`, `ffmpeg`, `yt-dlp`
- Piper base voice model in `/opt/raphael-tts/models/`
- Synthesis wrapper (`/opt/raphael-tts/scripts/raphael_speak.py`)
- Reference audio extractor (`/opt/raphael-tts/scripts/extract_ref.sh`)
- Directory structure: `models/`, `refs/`, `output/`, `scripts/`

---

## 2. What Each Service Does (Plain English)

- **Piper voice model (`en_US-amy-medium`)** – A pre-trained ONNX neural TTS model downloaded from `rhasppy/piper-voices` on HuggingFace. Serves as the base voice before fine-tuning.

- **TTS HTTP server (`server.py`)** – A Python HTTP API on port **8880** exposing `/health` and `/v1/audio/speech`. Accepts text, runs ONNX inference (GPU-accelerated on `thinkpad-p53`), and returns a WAV audio stream. Uses `espeak-ng` for phoneme ID mapping.

- **Kokoro TTS engine** – An alternative synthesis backend on `agx-orin` that generates speech via `kokoro.create()`. Applies custom DSP post-processing (`apply_raphael_dsp`) for stereo output. Maps voice aliases (`great_sage`, `raphael`, `amy`) to `af_aoede`.

- **Fine-tuned `raphael.onnx`** – The latest Lightning checkpoint is exported to ONNX via `piper.train.export_onnx`, then deployed to `agx-orin` to replace the base voice.

- **Synthesis wrapper (`raphael_speak.py`)** – A CLI script on `pi4-worker-01` that runs ONNX inference locally using native Alpine `py3-onnxruntime` + `espeak-ng` (no GPU, no HTTP server).

- **Reference audio extractor (`extract_ref.sh`)** – Pulls a specific YouTube clip (09:52–10:11), extracts audio via `yt-dlp`, then cleans it with `ffmpeg` (highpass/lowpass filtering, loudness normalization to 22050 Hz mono).

- **STT sidecar (`raphael-stt`)** – A faster-whisper speech-to-text service on `agx-orin`, running as user `maynard`, managed by systemd.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target | Purpose |
|----------|--------|---------|
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Full TTS server + training env |
| `deploy_raphael_tts_alpine.yml` | `pi4-worker-01` | Lightweight native ONNX CLI |
| `deploy-orin-kokoro.yml` | `agx-orin` | Kokoro TTS + DSP server |
| `deploy-orin-multimodal.yml` | `agx-orin` | Multimodal stack + STT |
| `migrate-raphael-voice.yml` | All three | Export → deploy fine-tuned voice |

### Voice Migration Flow (`migrate-raphael-voice.yml`)

1. **Export** – On `thinkpad-p53`, find the newest `.ckpt` file (excluding `amy-medium-base.ckpt`), export to ONNX via `piper.train.export_onnx`.
2. **Stage** – Fetch `raphael.onnx` + `.json` to `/tmp/raphael-voice/` on the control node.
3. **Deploy** – Copy to `agx-orin:/opt/raphael-multimodal/tts/voices/`, restart `raphael-tts`.
4. **Verify** – Hit `http://localhost:8880/health` (5 retries, 1s delay), confirm `voice_loaded: true`.
5. **Retire** – Stop/disable legacy `raphael-tts` on `pi4-worker-01` and `thinkpad-p53`.

### Data Flow & Ports

- **Port 8880** – TTS HTTP API on `agx-orin` and `thinkpad-p53`. Endpoints: `GET /health`, `POST /v1/audio/speech` (returns `audio/wav`).
- **Systemd units** – `raphael-tts` (TTS server) and `raphael-stt` (whisper STT) on `agx-orin`. Both run as user `maynard`.
- **Model paths** – Base voice at `/opt/piper/voices/` (Ubuntu) or `/opt/raphael-tts/models/` (Alpine). Fine-tuned voice at `/opt/raphael-multimodal/tts/voices/` on `agx-orin`.
- **Audio pipeline** – Text → `espeak-ng` phoneme IDs → ONNX inference → WAV bytes → HTTP response. Kokoro path: text → `kokoro.create()` → DSP post-processing → stereo WAV.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 05:51 AM EST.*
