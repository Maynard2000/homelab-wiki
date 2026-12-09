# Raphael Voice Pipeline – End-to- End Voice Orchestration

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

---

## 2. What Each Service Does (Plain English)

### TTS HTTP Server (`raphael-tts`)

A lightweight Python HTTP server exposing `POST /v1/audio/speech`. Callers send JSON with an `input` text field and optional `voice` parameter. The server:

1. Loads the ONNX voice model into memory at startup
2. Converts input text to phoneme IDs via `espeak-ng`
3. Runs inference through ONNX Runtime (GPU on `thinkpad-p53`, CPU on Jetson/Alpine)
4. Returns a WAV audio stream (`audio/wav`)

On `agx-orin`, the Kokoro variant maps voice aliases (`great_sage`, `raphael`, `amy`, `af_aoede`) to Kokoro's native voice `af_aoede`, applies custom DSP post-processing (`apply_raphael_dsp`), and outputs stereo PCM at the model's sample rate.

A `/health` endpoint returns JSON status including `voice_loaded: true/false` for readiness checks.

### STT Sidecar (`raphael-stt`)

A faster-whisper speech-to-text service running as a systemd unit under user `maynard` on `agx-orin`. Provides transcription capability to complement the TTS pipeline for full voice interaction.

### Synthesis Wrapper (`raphael_speak.py`)

A CLI script on `pi4-worker-01` that performs local ONNX inference without an HTTP server—suitable for lightweight, on-demand speech on resource-constrained hardware.

### Reference Audio Extractor (`extract_ref.sh`)

Downloads a specific YouTube segment via `yt-dlp`, then applies highpass/lowpass filtering and loudness normalization via `ffmpeg` to produce a clean 22050 Hz mono reference clip (`raphael_ref_predator.wav`) used for voice training.

---

## 3. How It's Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target | Purpose |
|----------|--------|---------|
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Full TTS server + training env |
| `deploy_raphael_tts_alpine.yml` | `pi4-worker-01` | Lightweight CLI synthesis |
| `deploy-orin-kokoro.yml` | `agx-orin` | Kokoro TTS engine |
| `deploy-orin-multimodal.yml` | `agx-orin` | Multimodal TTS + STT |
| `migrate-raphael-voice.yml` | All nodes | Export & redistribute voice |

### Voice Migration Flow (`migrate-raphael-voice.yml`)

This is the critical end-to-end pipeline:

1. **Export** – On `thinkpad-p53`, finds the latest PyTorch Lightning checkpoint (`.ckpt`), exports it to ONNX format (`raphael.onnx`) via `piper.train.export_onnx`
2. **Stage** – Fetches `raphael.onnx` + `raphael.onnx.json` to `ai-master` at `/tmp/raphael-voice/`
3. **Deploy** – Copies files to `agx-orin` at `/opt/raphael-multimodal/tts/voices/`, restarts `raphael-tts`
4. **Verify** – Polls `http://localhost:8880/health` (5 retries, 1s delay) until status 200
5. **Retire** – Stops/disables legacy `raphael-tts` on `pi4-worker-01`

### Data Flow Summary

```
thinkpad-p53 (training)
  → exports raphael.onnx → ai-master staging
    → deploys to agx-orin (Kokoro TTS :8880)
      → serves /v1/audio/speech to callers

pi4-worker-01 (Alpine)
  → local CLI synthesis via raphael_speak.py
  → no HTTP server (legacy service retired)
```

### Key Ports & Endpoints

- **8880** – TTS HTTP API on both `thinkpad-p53` and `agx-orin`
  - `POST /v1/audio/speech` – text → WAV synthesis
  - `GET /health` – readiness probe

### Systemd Units

- `raphael-tts` – TTS server (active on `agx-orin`; disabled on `thinkpad-p53` and `pi4-worker-01` post-migration)
- `raphael-stt` – faster-whisper STT sidecar on `agx-orin` (user: `maynard`)

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 12:04 PM EST.*
