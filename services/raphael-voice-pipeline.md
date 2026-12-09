# Raphael Voice Pipeline – End-to-End Voice Orchestration

## Overview

The Raphael Voice Pipeline is a multi-node, Ansible-driven system that trains, fine-tunes, exports, and deploys a custom neural TTS voice for the homelab assistant. It leverages the **Piper** TTS framework, **ONNX Runtime**, and **Kokoro** to produce speech synthesis across heterogeneous hardware. The pipeline is fully automated via Ansible playbooks stored in `homelab-iac`.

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

A lightweight Python HTTP server exposing `POST /v1/audio/speech`. It accepts a JSON body with an `input` text field and optional `voice` parameter, synthesizes a WAV audio buffer, and returns it as `audio/wav`.

- **On `thinkpad-p53`**: Uses the base Piper ONNX model via `onnxruntime-gpu` with CUDA. Text is phonemized through `espeak-ng --ipa=3`, converted to phoneme IDs, then fed into the ONNX session.
- **On `agx-orin`**: Uses the **Kokoro** engine. Voice names like `great_sage`, `raphael`, `amy`, or `af_aoede` all map to the `af_aoede` Kokoro voice. Output is post-processed through `apply_raphael_dsp` for stereo PCM at the model's sample rate.

A `/health` endpoint returns JSON with `status: "ok"` and `voice_loaded: true/false` for readiness checks.

### STT Sidecar (`raphael-stt`)

A faster-whisper speech-to-text service running on `agx-orin` under user `maynard`. It provides transcription capability as a companion to the TTS pipeline, enabling full voice-in/voice-out loops.

### CLI Synthesis (`pi4-worker-01`)

A lightweight, no-server approach. The `raphael_speak.py` script runs ONNX inference directly via `py3-onnxruntime` and pipes output through `espeak-ng` for phonemization. Suitable for cron jobs or scripted announcements without a persistent HTTP service.

### Reference Audio Extractor

The `extract_ref.sh` script on `pi4-worker-01` uses `yt-dlp` to pull a specific audio segment from a YouTube URL, then applies ffmpeg filtering (highpass 120 Hz, lowpass 8 kHz, loudness normalization) to produce a clean 22050 Hz mono reference clip for voice training.

---

## 3. How It's Deployed & Wired Together

### Deployment Flow

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│ thinkpad-p53    │────▶│ ai-master staging │────▶│ agx-orin        │
│ (train/export)  │     │ /tmp/raphael-voice│     │ (serve Kokoro)  │
└─────────────────┘     └──────────────────┘     └─────────────────┘
```

1. **Training & Export** (`migrate-raphael-voice.yml`):
   - Finds the latest PyTorch Lightning `.ckpt` on `thinkpad-p53`
   - Exports to ONNX via `piper.train.export_onnx` → `/opt/raphael-tts/exported/raphael.onnx`
   - Copies config alongside as `raphael.onnx.json`
   - Fetches both files to `ai-master:/tmp/raphael-voice/`
   - Stops/disables legacy `raphael-tts` on `thinkpad-p53` and `pi4-worker-01`

2. **Deploy to `agx-orin`**:
   - Copies `raphael.onnx` + `.json` to `/opt/raphael-multimodal/tts/voices/`
   - Restarts `raphael-tts` systemd unit
   - Verifies health via `GET http://localhost:8880/health` (retries 5×, 1s delay)

### Key Ports & Endpoints

| Service | Port | Endpoint |
|---------|------|----------|
| TTS (agx-orin) | 8880 | `POST /v1/audio/speech` |
| TTS Health | 8880 | `GET /health` |
| TTS (thinkpad-p53) | 8880 | `POST /v1/audio/speech` |

### Systemd Units

- **`raphael-tts.service`** – Runs on `agx-orin`, keeps the Kokoro TTS HTTP server alive. Restarted after voice model updates.
- **`raphael-stt.service`** – Runs on `agx-orin` as user `maynard`, starts after `network.target`. Provides faster-whisper transcription.

### Data Flow Summary

1. **Text input** → HTTP POST to port 8880
2. **Phonemization** → `espeak-ng` (thinkpad-p53) or Kokoro internal (agx-orin)
3. **ONNX inference** → GPU-accelerated on thinkpad-p53, native on agx-orin
4. **DSP post-processing** → `apply_raphael_dsp` on agx-orin (stereo, normalized)
5. **WAV output** → Returned as `audio/wav` response body

### Ansible Playbook Inventory

| Playbook | Target | Purpose |
|----------|--------|---------|
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Full TTS server + training env |
| `deploy_raphael_tts_alpine.yml` | `pi4-worker-01` | Lightweight CLI synthesis |
| `deploy-orin-kokoro.yml` | `agx-orin` | Kokoro TTS engine |
| `deploy-orin-multimodal

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 03:10 PM EST.*
