# Raphael Voice Pipeline – End-to-End Voice Orchestration

## Overview

The Raphael Voice Pipeline is a multi-node, Ansible-driven system that trains, fine-tunes, exports, and deploys a custom neural TTS voice for the homelab assistant. It leverages the **Piper** TTS framework, **ONNX Runtime**, and **Kokoro** to produce speech synthesis across heterogeneous hardware. The pipeline achieves **0.645 ECAPA-TDNN cosine similarity** against the 68-clip verified English dub centroid using a two-hop acoustic synthesis design with pre-cached, monotone-calibrated Great Sage openers.

---

## 1. What Is Installed & Configured

| Node | Role |
|------|------|
| `thinkpad-p53` | Training, export, TTS HTTP server |
| `agx-orin` | Kokoro TTS, fine-tuned voice, STT sidecar |
| `worker-01` | Lightweight CLI synthesis (Alpine) |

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
- Piper voice model in `/opt/raphael-tts/models/`
- CLI synthesis wrapper `raphael_speak.py` in `/opt/raphael-tts/scripts/`
- Reference audio extractor `extract_ref.sh` (yt-dlp + ffmpeg pipeline)
- No persistent HTTP server – on-demand CLI synthesis only

---

## 2. What Each Service Does (Plain English)

### TTS HTTP Server (`raphael-tts`)

A lightweight Python HTTP server exposing `POST /v1/audio/speech` and `GET /health`. It accepts JSON with an `input` text field, runs the ONNX model to generate a waveform, and returns a WAV byte stream. On `thinkpad-p53` it uses CUDA-accelerated ONNX Runtime; on `agx-orin` it uses Kokoro with DSP post-processing.

### STT Sidecar (`raphael-stt`)

A faster-whisper speech-to-text service running on `agx-orin` under user `maynard`. It transcribes incoming audio into text, completing the voice loop (speech → text → LLM → text → speech).

### CLI Synthesis Wrapper (`raphael_speak.py`)

A standalone Python script on `worker-01` that loads the ONNX model, runs espeak-ng for phoneme conversion, and outputs WAV files directly. No server – designed for batch or scripted use.

### Reference Audio Extractor (`extract_ref.sh`)

Downloads a specific YouTube segment via `yt-dlp`, then applies ffmpeg filtering (highpass/lowpass, loudness normalization) to produce a clean 22050 Hz mono reference clip for voice cloning or style transfer.

### Great Sage Opener System (`static/app.js` + `static/openers/*.wav`)

Responses open with one of 10 canonical markers (`Notice.`, `Answer.`, `Affirmative.`, etc.). Each opener is pre-generated with comma-carrier prosody, 65% F0 pitch flattening (via `parselmouth`), RVC v2 conversion, and Whisper word-end trimming. Served from `/static/openers/` with 0ms latency followed by a 380ms cadence pause before the spoken body.

---

## 3. How It's Deployed & Wired Together

### Deployment Flow

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│ deploy_raphael_ │     │ migrate-raphael- │     │ deploy-orin-     │
│ tts_ubuntu.yml  │────▶│ voice.yml        │────▶│ multimodal.yml   │
│ (thinkpad-p53)  │     │ (export+push)    │     │ (agx-orin)       │
└─────────────────┘     └──────────────────┘     └─────────────────┘
```

1. **Base setup** (`deploy_raphael_tts_ubuntu.yml`): Installs system deps, creates venv, downloads base Piper model, deploys HTTP server on `thinkpad-p53`.

2. **Training** (PyTorch Lightning under `/opt/piper/piper-repo/`): Fine-tunes the base model on target voice data, producing `.ckpt` checkpoints in `lightning_logs/`.

3. **Export & migration** (`migrate-raphael-voice.yml`): Finds the newest `.ckpt`, exports to `raphael.onnx` via `piper.train.export_onnx`, fetches to `ai-master` staging (`/tmp/raphael-voice/`), then pushes to `agx-orin` at `/opt/raphael-multimodal/tts/voices/`. Restarts `raphael-tts` and verifies health. Also retires legacy TTS on `worker-01`.

4. **Alpine deployment** (`deploy_raphael_tts_alpine.yml`): Installs native packages via `apk` (no C++ compilation), downloads model, deploys CLI scripts.

### Key Ports & Endpoints

- **Port 8880** – TTS HTTP API on both `thinkpad-p53` and `agx-orin`
  - `GET /health` → `{"status": "ok", "voice_loaded": true}`
  - `POST /v1/audio/speech` → WAV audio response

### Systemd Units

| Unit | Node | Purpose |
|------|------|---------|
| `raphael-tts` | `agx-orin` | Kokoro TTS server (port 8880) |
| `raphael-stt` | `agx-orin` | faster-whisper STT sidecar |

### Data Flow (Voice Request)

1. Client sends text to `POST /v1/audio/speech` on port 8880
2. Server loads voice model (ONNX session with CUDA or CPU provider)
3. Text → phonemes via espeak-ng → model inference → waveform
4. (On `agx-orin`) DSP post-processing via `apply_raphael_dsp`
5. WAV bytes returned to client
6. Great Sage opener WAV served from static files with 380ms pause

### Model Lineage

```
en_US-amy-medium.onnx (base)
    → fine-tuned .ckpt (PyTorch Lightning)
        → raphael.onnx (exported)
            → deployed to agx-orin for Kokoro inference
```

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| TTS | Text-to-Speech | Core function – converts text to spoken audio |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 08:05 AM EST.*
