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
- CLI synthesis wrapper `/opt/raphael-tts/scripts/raphael_speak.py`
- Reference audio extractor `/opt/raphael-tts/scripts/extract_ref.sh`

---

## 2. What Each Service Does (Plain English)

### TTS HTTP Server (`raphael-tts`)
A lightweight Python HTTP server exposing `POST /v1/audio/speech`. It accepts a JSON body with an `input` text field, runs the ONNX model to generate a waveform, and returns a WAV audio response. A `/health` endpoint reports whether the voice model loaded successfully. On `thinkpad-p53` it uses CUDA GPU acceleration; on `agx-orin` it runs Kokoro with DSP post-processing.

### STT Sidecar (`raphael-stt`)
A faster-whisper speech-to-text service running as a systemd unit under user `maynard` on `agx-orin`. It transcribes incoming audio, completing the voice loop (speech → text → LLM → text → speech).

### CLI Synthesis Wrapper (`raphael_speak.py`)
A standalone Python script on `worker-01` that invokes ONNX Runtime directly (no HTTP server). It uses `espeak-ng` for phoneme conversion and produces WAV output to `/opt/raphael-tts/output/`. This is the lightweight fallback for nodes that don't need a persistent server.

### Reference Audio Extractor (`extract_ref.sh`)
Downloads a specific YouTube segment using `yt-dlp`, then applies highpass/lowpass filtering and loudness normalization via `ffmpeg` to produce a clean 22 kHz mono reference clip for voice cloning evaluation.

### Frontend Cue Splitter
Responses open with one of 10 canonical Great Sage markers (`Notice.`, `Answer.`, `Affirmative.`, etc.). Each opener is a pre-generated WAV file served from `/static/openers/` with 0 ms latency, followed by a 380 ms cadence pause before the synthesized body begins. Openers use comma-carrier prosody, 65% F0 pitch flattening (via `parselmouth`), RVC v2 conversion, and Whisper `word_end` trimming.

---

## 3. How It's Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target | Purpose |
|----------|--------|---------|
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Full TTS server + training env |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Lightweight CLI synthesis |
| `deploy-orin-kokoro.yml` | `agx-orin` | Kokoro TTS engine |
| `deploy-orin-multimodal.yml` | `agx-orin` | Multimodal (TTS + STT) |
| `migrate-raphael-voice.yml` | All nodes | Export fine-tuned model, deploy to agx-orin |

### Voice Migration Flow (`migrate-raphael-voice.yml`)

1. **Export** – Finds the newest PyTorch Lightning `.ckpt` on `thinkpad-p53`, exports it to `raphael.onnx` via `piper.train.export_onnx`
2. **Fetch** – Copies `raphael.onnx` + `.json` to `ai-master` staging at `/tmp/raphael-voice/`
3. **Deploy** – Pushes files to `agx-orin:/opt/raphael-multimodal/tts/voices/`
4. **Restart** – Restarts `raphael-tts` systemd unit on `agx-orin`
5. **Verify** – Polls `http://localhost:8880/health` (5 retries, 1s delay) until HTTP 200
6. **Retire** – Stops/disables legacy `raphael-tts` on `thinkpad-p53` and `worker-01`

### Port & Service Map

- **Port 8880** – TTS HTTP API on both `thinkpad-p53` and `agx-orin`
- **Systemd units**: `raphael-tts` (TTS server), `raphael-stt` (whisper sidecar on agx-orin only)
- **Data flow**: Text → espeak-ng phonemes → ONNX model inference → WAV bytes → HTTP response

### Key Paths

- `/opt/piper/voices/` – Base Piper model files (thinkpad-p53)
- `/opt/raphael-tts/exported/` – Fine-tuned ONNX exports (thinkpad-p53)
- `/opt/raphael-multimodal/tts/voices/` – Deployed fine-tuned voice (agx-orin)
- `/opt/raphael-tts/models/` – Voice model on worker-01
- `/opt/raphael-tts/scripts/` – Synthesis and extraction scripts

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| TTS | Text-to-Speech | Core function – converts text to spoken audio |
| STT | Speech-to-Text | Completes the voice loop via faster-whisper |
| ONNX | Open Neural Network Exchange | Portable model format enabling inference across hardware |
| DSP | Digital Signal Processing | Post-processing (pitch, filtering) applied to synthesized audio |
| CLI | Command-Line Interface | Worker-01 uses CLI-only synthesis (no HTTP server) |
| WAV | Waveform Audio File Format | Output format for all synthesized speech |
|

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 11:50 AM EST.*
