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
- Voice model in `/opt/raphael-tts/models/`
- CLI synthesis wrapper `raphael_speak.py` in `/opt/raphael-tts/scripts/`
- Reference audio extractor `extract_ref.sh` (yt-dlp + ffmpeg pipeline)

---

## 2. What Each Service Does (Plain English)

### TTS HTTP Server (`/opt/piper/server.py` on `thinkpad-p53`)

A lightweight Python HTTP server that accepts text via POST to `/v1/audio/speech`, runs it through espeak-ng for phoneme conversion, feeds phoneme IDs into the ONNX model via `onnxruntime` (GPU-accelerated with CUDA fallback to CPU), and returns a WAV audio stream. It also exposes `/health` for liveness checks.

### Kokoro TTS + STT Sidecar (`agx-orin`)

The **primary production voice node**. Runs the fine-tuned `raphael.onnx` model behind a FastAPI-style HTTP server on port 8880. The companion `raphael-stt` systemd unit runs faster-whisper for speech-to-text, enabling full voice-in/voice-out loops. DSP post-processing (`apply_raphael_dsp`) applies pitch and prosody shaping to match the Great Sage character.

### Fine-Tuned Voice Export (`migrate-raphael-voice.yml`)

This playbook automates the full voice lifecycle:
1. Finds the latest PyTorch Lightning checkpoint on `thinkpad-p53`
2. Exports it to ONNX format (`raphael.onnx`)
3. Fetches the model to a staging directory
4. Deploys it to `agx-orin`'s voices directory
5. Restarts the TTS service and verifies health
6. Retires legacy TTS services on `thinkpad-p53` and `worker-01`

### Frontend Cue Splitter (Great Sage Openers)

Responses open with one of 10 canonical markers (`Notice.`, `Answer.`, `Affirmative.`, etc.). Each opener is a pre-generated WAV file with comma-carrier prosody, 65% F0 pitch-flattening (via `parselmouth`), RVC v2 conversion, and Whisper word-end trimming. Served from `/static/openers/` with 0ms latency followed by a 380ms cadence pause before the spoken body.

---

## 3. How It's Deployed & Wired Together

### Deployment Flow

```
thinkpad-p53 (train) → export ONNX → fetch to staging → deploy to agx-orin → restart + health check
```

### Key Ports & Endpoints

- **Port 8880** – TTS HTTP API on both `thinkpad-p53` and `agx-orin`
  - `POST /v1/audio/speech` – accepts text, returns WAV
  - `GET /health` – returns JSON with `status: "ok"` and `voice_loaded: true/false`

### Systemd Units

| Unit | Node | Purpose |
|------|------|---------|
| `raphael-tts` | `agx-orin` | Kokoro TTS server (port 8880) |
| `raphael-stt` | `agx-orin` | faster-whisper STT (user: `maynard`) |

### Ansible Playbooks

- `deploy_raphael_tts_ubuntu.yml` – Full Piper setup on `thinkpad-p53`
- `deploy_raphael_tts_alpine.yml` – Native Alpine TTS on `worker-01`
- `deploy-orin-kokoro.yml` / `deploy-orin-multimodal.yml` – Kokoro + STT on `agx-orin`
- `migrate-raphael-voice.yml` – Export fine-tuned checkpoint and deploy to production

### Data Flow

1. **Training**: Audio clips → PyTorch Lightning on `thinkpad-p53` → `.ckpt` checkpoint
2. **Export**: Checkpoint → `piper.train.export_onnx` → `raphael.onnx` + config JSON
3. **Deploy**: Ansible copies model to `agx-orin`, restarts service
4. **Inference**: HTTP POST → Kokoro/Piper engine → WAV response
5. **Frontend**: Pre-cached openers play instantly, then streamed body audio follows

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA | Full Name | Why It Matters Here |
|-----|-----------|---------------------|
| TTS | Text-to-Speech | Core function – converts text to Raphael's voice |
| STT | Speech-to-Text | Enables voice input via faster-whisper sidecar |
| ONNX | Open Neural Network Exchange | Portable model format for cross-hardware inference |
| DSP | Digital Signal Processing | Post-processing for pitch/prosody shaping |
| F0 | Fundamental Frequency | Pitch contour – flattened 65% for monotone character |
| RVC | Retrieval-based Voice Conversion | Converts voice characteristics to match target |
| KV-cache | Key-Value Cache | Not used here, but relevant for LLM inference co-located |
| IaC | Infrastructure as Code | All deployments are Ansible playbooks (version-controlled) |
| CLI | Command-Line Interface | `worker-01` uses CLI synthesis, not HTTP server |
| GPU | Graphics Processing Unit | `thinkpad-p53` uses CUDA for accelerated inference |
| WAV | Waveform Audio File Format | Output format for all synthesized speech |
| API | Application Programming Interface | HTTP endpoints for programmatic voice access |
| DSP | Digital Signal Processing | `apply_raphael_dsp` shapes the voice

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 01:05 PM EST.*
