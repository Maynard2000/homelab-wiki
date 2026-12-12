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

---

## 2. What Each Service Does (Plain English)

### TTS HTTP Server (port 8880)

Both `thinkpad-p53` and `agx-orin` expose a `/v1/audio/speech` endpoint. A client POSTs JSON with an `input` text field; the server runs the ONNX model, writes a WAV buffer, and returns it as `audio/wav`. A `/health` endpoint reports `{"status": "ok", "voice_loaded": true/false}` for readiness checks.

### STT Sidecar (`raphael-stt`)

On `agx-orin`, a separate systemd unit runs **faster-whisper** under user `maynard`. This provides speech-to-text so the assistant can transcribe incoming audio before processing.

### CLI Synthesis (`worker-01`)

A lightweight Python script (`raphael_speak.py`) uses ONNX Runtime + espeak-ng phonemization to produce speech locally without a server. Useful for batch jobs or air-gapped synthesis.

### Reference Audio Extractor

`extract_ref.sh` pulls a specific YouTube segment (09:52–10:11), normalizes loudness (`loudnorm=I=-16:TP=-1.0:LRA=11`), and saves a clean 22050 Hz mono WAV as a voice-cloning reference.

### Frontend Cue Splitter (Great Sage Openers)

Responses open with one of 10 canonical markers (`Notice.`, `Answer.`, `Affirmative.`, etc.). Each opener is a pre-generated WAV file served from `/static/openers/` with 0 ms latency, followed by a 380 ms cadence pause. Openers use comma-carrier prosody, 65% F0 pitch flattening (via `parselmouth`), RVC v2 conversion, and Whisper `word_end` trimming.

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

```
┌─────────────────────────────────────────────────────────┐
│  Ansible Playbooks (homelab-iac/playbooks/)            │
│                                                         │
│  deploy_raphael_tts_ubuntu.yml  → thinkpad-p53         │
│  deploy-orin-kokoro.yml         → agx-orin             │
│  deploy-orin-multimodal.yml     → agx-orin             │
│  deploy_raphael_tts_alpine.yml  → worker-01            │
│  migrate-raphael-voice.yml      → all three nodes      │
└─────────────────────────────────────────────────────────┘
```

### Model Migration (`migrate-raphael-voice.yml`)

This three-play sequence moves a fine-tuned voice from training to production:

1. **Export on `thinkpad-p53`** – Finds the latest `.ckpt` checkpoint, runs `piper.train.export_onnx` to produce `raphael.onnx`, copies the config JSON alongside it, then fetches both files to `/tmp/raphael-voice/` on the control node.
2. **Deploy to `agx-orin`** – Copies `raphael.onnx` + `.json` into `/opt/raphael-multimodal/tts/voices/`, restarts `raphael-tts`, and polls `/health` until status 200.
3. **Retire legacy on `worker-01`** – Stops and disables the old `raphael-tts` systemd unit (no longer needed there).

### Ports & Data Flow

| Service | Port | Protocol |
|---------|------|----------|
| TTS HTTP (thinkpad-p53) | 8880 | HTTP |
| TTS HTTP (agx-orin) | 8880 | HTTP |
| STT Sidecar (agx-orin) | internal | systemd |

- Client → POST `/v1/audio/speech` → TTS server → WAV response
- Audio input → `raphael-stt` → transcribed text → LLM pipeline
- Pre-cached openers served statically (no model inference needed)

### Systemd Units

| Unit | Node | Purpose |
|------|------|---------|
| `raphael-tts` | `agx-orin` | Kokoro/Piper TTS server |
| `raphael-stt` | `agx-orin` | faster-whisper STT |

Both run under user `maynard` with `After=network.target`.

### Key Paths

- `/opt/piper/voices/` – base ONNX voice models
- `/opt/piper/venv` – Python environment (GPU-accelerated)
- `/opt/raphael-tts/exported/` – fine-tuned ONNX exports
- `/opt/raphael-multimodal/tts/voices/` – production voice on agx-orin
- `/opt/raphael-tts/models/` – worker-01 voice models
- `/opt/raphael-tts/scripts/` – CLI tools and extractors

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | Core function – converts text to spoken audio |
| **STT** | Speech-to-Text | Transcribes user audio before LLM processing |
| **

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 03:36 PM EST.*
