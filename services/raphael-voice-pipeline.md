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

A lightweight Python HTTP server exposing `POST /v1/audio/speech` and `GET /health`. It accepts a JSON body with an `input` text field, runs the ONNX model to generate a waveform, and returns a WAV byte stream. On `thinkpad-p53` it uses CUDA GPU acceleration; on `agx-orin` it runs Kokoro with DSP post-processing. The `/health` endpoint reports `{"status": "ok", "voice_loaded": true/false}` for monitoring.

### STT Sidecar (`raphael-stt`)

A faster-whisper speech-to-text service running as a systemd unit on `agx-orin` under user `maynard`. It transcribes incoming audio into text, completing the voice loop (speech → text → LLM → text → speech).

### Two-Hop Acoustic Synthesis (Frontend Cue Splitter)

Responses open with one of 10 canonical Great Sage/Raphael markers (`Notice.`, `Answer.`, `Affirmative.`, etc.). Each opener is a pre-generated WAV file served from `/static/openers/` with 0ms latency, followed by a 380ms cadence pause. The spoken body is then synthesized by the TTS engine. This split eliminates first-token latency for the listener.

### Voice Training & Export Pipeline

On `thinkpad-p53`, PyTorch Lightning fine-tunes the base `en_US-amy-medium` model against reference clips. The `migrate-raphael-voice.yml` playbook finds the latest `.ckpt` checkpoint, exports it to ONNX format (`raphael.onnx`), fetches it to a staging path, then pushes it to `agx-orin` and restarts the service.

---

## 3. How It's Deployed & Wired Together

### Deployment Flow

1. **Base install** – Ansible playbooks (`deploy_raphael_tts_ubuntu.yml`, `deploy-orin-kokoro.yml`, `deploy_raphael_tts_alpine.yml`) install dependencies, download voice models, and write server scripts.
2. **Fine-tune** – Training runs on `thinkpad-p53` using PyTorch Lightning with reference audio extracted via `extract_ref.sh` (yt-dlp pulls a YouTube clip, ffmpeg normalizes to 22050 Hz mono).
3. **Export & migrate** – `migrate-raphael-voice.yml` exports the checkpoint to ONNX, fetches to `/tmp/raphael-voice/`, copies to `agx-orin`, restarts `raphael-tts`, and verifies health via `GET /health`.
4. **Retire legacy** – The same migration playbook stops/disables `raphael-tts` on `thinkpad-p53` and `worker-01` (now CLI-only).

### Ports & Endpoints

| Service | Port | Protocol |
|---------|------|----------|
| `raphael-tts` (all nodes) | 8880 | HTTP |
| `raphael-stt` (agx-orin) | varies | HTTP |

### Data Flow

```
User text → [Frontend Cue Splitter: opener WAV + 380ms pause]
          → [TTS engine: Kokoro/Piper ONNX → WAV bytes]
          → Speaker output

User audio → [raphael-stt: faster-whisper → text]
           → [LLM harness → response text]
           → [TTS pipeline → speech]
```

### Systemd Units

- **`raphael-tts.service`** – Runs the Kokoro/Piper HTTP server on port 8880. Configured with `After=network.target`, `Type=simple`.
- **`raphael-stt.service`** – Runs faster-whisper sidecar on `agx-orin`, user `maynard`.

### Key File Paths

- `/opt/piper/voices/` – Base ONNX voice models (thinkpad-p53)
- `/opt/piper/server.py` – TTS HTTP server script (thinkpad-p53)
- `/opt/raphael-tts/exported/` – Fine-tuned ONNX exports (thinkpad-p53)
- `/opt/raphael-multimodal/tts/voices/` – Deployed fine-tuned voice (agx-orin)
- `/opt/raphael-tts/scripts/raphael_speak.py` – CLI synthesis (worker-01)
- `/opt/raphael-tts/refs/` – Reference audio clips for training

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | Core function – converts text to spoken audio |
| **STT** | Speech-to-Text | Completes the voice loop by transcribing user audio |
| **ONNX** | Open Neural Network Exchange | Portable model format enabling inference across CPUs/GPUs |
| **DSP** | Digital Signal Processing | Post-processing (pitch, normalization) applied to synthesized audio |
| **WAV** | Waveform Audio File Format | Output container format for synthesized speech |
| **HTTP** | HyperText Transfer Protocol | Transport protocol for the TTS/STT

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 08:42 PM EST.*
