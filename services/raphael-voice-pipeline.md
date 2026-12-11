# Raphael Voice Pipeline – End-to-End Voice Orchestration

## Overview

The Raphael Voice Pipeline is a multi-node, Ansible-driven system that trains, fine-tunes, exports, and deploys a custom neural TTS voice for the homelab assistant. It leverages the **Piper** TTS framework, **ONNX Runtime**, and **Kokoro** to produce speech synthesis across heterogeneous hardware. The pipeline is fully automated via Ansible playbooks stored in `homelab-iac`.

---

## 1. What Is Installed & Configured

| Node | Role |
|------|------|
| `thinkpad-p53` | Training, export, TTS HTTP server |
| `agx-orin` | Kokoro TTS, fine-tuned voice, STT sidecar |
| `worker-01` | Lightweight CLI synthesis (Alpine) |

> **Note:** `worker-01` was previously named `pi4-worker-01`; it has been renamed in telemetry, triage, and inventory (commit `da25942`).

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

**`worker-01`** (Alpine – `deploy_raphael_tts_alpine.yml`)
- Native Alpine packages: `py3-onnxruntime`, `py3-numpy`, `espeak-ng`, `ffmpeg`, `yt-dlp`
- Piper voice model (`en_US-amy-medium.onnx` + `.json`) in `/opt/raphael-tts/models/`
- CLI synthesis wrapper (`/opt/raphael-tts/scripts/raphael_speak.py`)
- Reference audio extractor (`/opt/raphael-tts/scripts/extract_ref.sh`)

---

## 2. What Each Service Does (Plain English)

| Service | Node | Purpose |
|---------|------|---------|
| `raphael-tts` | `agx-orin` | Kokoro TTS HTTP API on `:8880` |
| `raphael-stt` | `agx-orin` | faster-whisper STT sidecar |
| `server.py` | `thinkpad-p53` | Piper ONNX TTS HTTP API on `:8880` |

- **`raphael-tts` (agx-orin):** Accepts `POST /v1/audio/speech` with JSON `{input, voice}`. Maps voice aliases (`great_sage`, `raphael`, `amy`, `af_aoede`) to Kokoro's `af_aoede` voice. Synthesizes at speed 0.96, applies Raphael DSP (stereo widening), returns WAV. Exposes `GET /health` for readiness checks.
- **`raphael-stt` (agx-orin):** Runs faster-whisper as a systemd service under user `maynard`. Provides speech-to-text transcription as a sidecar to the TTS pipeline.
- **`server.py` (thinkpad-p53):** Lightweight Python HTTP server using ONNX Runtime with CUDA. Converts text → phoneme IDs via `espeak-ng` → ONNX inference → WAV output. Used for local training validation and export testing.

---

## 3. How It's Deployed & Wired Together

### Playbook Flow

| Playbook | Target | Action |
|----------|--------|--------|
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Install deps, venv, model, server |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Install deps, model, CLI scripts |
| `deploy-orin-kokoro.yml` | `agx-orin` | Kokoro engine + DSP + systemd |
| `deploy-orin-multimodal.yml` | `agx-orin` | Multimodal TTS + STT sidecar |
| `migrate-raphael-voice.yml` | all three | Export → deploy fine-tuned voice |

### Voice Migration Pipeline (`migrate-raphael-voice.yml`)

1. **Export on `thinkpad-p53`:** Finds the latest PyTorch Lightning `.ckpt` (excluding the base `amy-medium-base.ckpt`), exports it to ONNX via `piper.train.export_onnx`, copies `config.json` alongside as `raphael.onnx.json`.
2. **Fetch to staging:** `ansible.builtin.fetch` pulls both files to `/tmp/raphael-voice/` on the control node.
3. **Deploy to `agx-orin`:** Copies `raphael.onnx` + `.json` into `/opt/raphael-multimodal/tts/voices/`, restarts `raphael-tts`, then polls `http://localhost:8880/health` (5 retries, 1s delay) until HTTP 200.
4. **Retire legacy services:** Stops and disables `raphael-tts` on both `thinkpad-p53` and `worker-01` (idempotent, `failed_when: false`).

### Data Flow Summary

```
thinkpad-p53 (train/export)
  → raphael.onnx + .json fetched to control node
    → copied to agx-orin /opt/raphael-multimodal/tts/voices/
      → raphael-tts restarts, serves on :8880
        → Kokoro synthesizes with DSP, returns WAV
```

### Key Ports & Endpoints

- **Port 8880** – TTS HTTP API on both `thinkpad-p53` and `agx-orin`
- **`POST /v1/audio/speech`** – Main synthesis endpoint (JSON in, WAV out)
- **`GET /health`** – Readiness probe returning `{"status": "ok", "voice_loaded": true}`

### Systemd Units (agx-orin)

- `raphael-tts.service` – Kokoro TTS server, `Type=simple`, auto-restarts
- `raphael-stt.service` – faster-whisper sidecar, `User=maynard`, `After=network.target`

### Alpine-Specific Notes (`worker-01`)

- Uses native `apk` packages (no C++ compilation needed)
- Model URLs are base64-encoded in the playbook to prevent terminal path stripping
- Reference audio extractor downloads a YouTube clip, applies highpass/lowpass filtering and loudness normalization via `ffmpeg`, outputs a 22050 Hz mono WAV for voice cloning reference

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 08:45 PM EST.*
