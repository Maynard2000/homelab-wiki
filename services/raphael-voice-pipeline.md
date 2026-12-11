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
- Reference audio extractor script (`extract_ref.sh`)
- CLI synthesis wrapper (`raphael_speak.py`)

---

## 2. What Each Service Does (Plain English)

### Frontend Cue Splitter
Responses open with one of 10 canonical Great Sage markers (`Notice.`, `Answer.`, `Affirmative.`, etc.). Each opener is a pre-generated WAV file served from `/static/openers/` with **0 ms** latency, followed by a **380 ms** cadence pause. Openers use comma-carrier prosody, 65% F0 pitch-contour flattening (via `parselmouth`), RVC v2 conversion, and Whisper `word_end` trimming.

### TTS HTTP Server (`/v1/audio/speech`)
A FastAPI-compatible endpoint accepting JSON with an `input` text field. It loads the voice model at startup, synthesizes a WAV buffer, and returns it as `audio/wav`. A `/health` endpoint reports `status: ok` and `voice_loaded: true/false`.

### STT Sidecar (`raphael-stt`)
A **faster-whisper** speech-to-text service running as a systemd unit under user `maynard`. It transcribes incoming audio for the assistant's listening pipeline.

### Training & Export Pipeline
On `thinkpad-p53`, PyTorch Lightning fine-tunes the Piper model. The `migrate-raphael-voice.yml` playbook finds the latest `.ckpt` checkpoint, exports it to ONNX format (`raphael.onnx`), fetches it to a staging directory, then deploys it to `agx-orin` and restarts the TTS service.

### Reference Audio Extractor
`extract_ref.sh` uses `yt-dlp` to pull a specific audio segment from a YouTube video, then applies highpass/lowpass filtering and loudness normalization via `ffmpeg` to produce a clean reference clip.

---

## 3. How It's Deployed & Wired Together

### Deployment Flow

1. **`deploy_raphael_tts_ubuntu.yml`** → installs system deps, creates venv, downloads base voice model, deploys `server.py` on `thinkpad-p53`
2. **`deploy_raphael_tts_alpine.yml`** → installs native Alpine packages, downloads voice model, deploys CLI scripts on `worker-01`
3. **`deploy-orin-kokoro.yml` / `deploy-orin-multimodal.yml`** → deploys Kokoro TTS engine and STT sidecar on `agx-orin`
4. **`migrate-raphael-voice.yml`** → exports fine-tuned checkpoint → fetches to staging → copies to `agx-orin` → restarts `raphael-tts` → verifies health → retires legacy services on `thinkpad-p53` and `worker-01`

### Ports & Endpoints

- **Port 8880** – TTS HTTP server (both `thinkpad-p53` and `agx-orin`)
- **`/v1/audio/speech`** – POST endpoint for synthesis
- **`/health`** – GET health check (returns JSON with `status` and `voice_loaded`)

### Systemd Units

- **`raphael-tts`** – TTS service on `agx-orin` (restarted after voice migration)
- **`raphael-stt`** – faster-whisper STT sidecar on `agx-orin` (user: `maynard`, after `network.target`)

### Data Flow

```
Text Input → Frontend Cue Splitter (opener WAV, 0ms)
           → TTS Server (port 8880, /v1/audio/speech)
           → ONNX Inference (CUDA or CPU)
           → WAV Output
```

The `migrate-raphael-voice.yml` playbook orchestrates the full lifecycle: training checkpoint discovery → ONNX export → cross-node fetch → deployment → health verification → legacy retirement.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Meaning | Why It Matters Here |
|------------|---------|---------------------|
| **TTS** | Text-to-Speech | Core function – converts text to spoken audio |
| **STT** | Speech-to-Text | Reverse pipeline – transcribes audio for the assistant |
| **ONNX** | Open Neural Network Exchange | Portable model format enabling inference across hardware |
| **GPU** | Graphics Processing Unit | Accelerates ONNX inference via CUDA |
| **CPU** | Central Processing Unit | Fallback inference provider when GPU unavailable |
| **CLI** | Command-Line Interface | `worker-01` uses CLI synthesis, no HTTP server |
| **IaC** | Infrastructure as Code | Ansible playbooks in `homelab-iac` automate all deployments |
| **DSP** | Digital Signal Processing | Post-processing applied to Kokoro output (`apply_raphael_dsp`) |
| **F0** | Fundamental Frequency (pitch) | 65% flattening applied to openers for monotone calibration |
| **RVC** | Retrieval-based Voice Conversion | v2 conversion applied to opener WAVs for voice identity |
| **WAV** | Waveform Audio File Format | Output format for all synthesized speech |
| **CUDA** | Compute Unified Device Architecture | NVIDIA GPU runtime used by `onnxruntime-gpu` |
| **Venv** | Virtual Environment | Isolated Python dependency space at `/opt/piper/venv` |
| **ECAPA-TDNN** | Efficient CNNs with Positional Attention for speaker verification |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 01:48 AM EST.*
