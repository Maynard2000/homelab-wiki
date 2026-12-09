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

---

## 2. What Each Service Does (Plain English)

### TTS HTTP Server (`raphael-tts`)

A lightweight Python HTTP server listening on **port 8880**. It exposes two endpoints:

- **`GET /health`** – Returns JSON status including whether the voice model is loaded.
- **`POST /v1/audio/speech`** – Accepts a JSON body with `input` (text) and optional `voice` field. Returns a WAV audio response.

On `agx-orin`, the Kokoro-backed server maps voice aliases (`great_sage`, `raphael`, `amy`, `af_aoede`) to the `af_aoede` Kokoro voice, synthesizes at speed 0.96, then applies Raphael DSP post-processing (stereo widening, EQ shaping) before returning the WAV.

On `thinkpad-p53`, the Piper-backed server uses `espeak-ng` for phoneme ID conversion and ONNX Runtime with CUDA for GPU-accelerated inference.

### STT Sidecar (`raphael-stt`)

A systemd service on `agx-orin` running **faster-whisper** under user `maynard`. It provides speech-to-text transcription as a companion to the TTS pipeline, enabling full voice I/O on the Jetson node.

### Synthesis Wrapper (`raphael_speak.py`)

A CLI script on `pi4-worker-01` that runs Piper ONNX inference locally using `py3-onnxruntime` and `espeak-ng`—no HTTP server, no GPU. Suitable for lightweight, on-demand speech on ARM hardware.

### Reference Audio Extractor (`extract_ref.sh`)

A bash script on `pi4-worker-01` that uses `yt-dlp` + `ffmpeg` to download and clean a specific audio segment from a YouTube reference clip, producing a normalized 22050 Hz mono WAV for voice training reference.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target | Purpose |
|----------|--------|---------|
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Full TTS server + training env |
| `deploy_raphael_tts_alpine.yml` | `pi4-worker-01` | Lightweight CLI synthesis |
| `deploy-orin-kokoro.yml` | `agx-orin` | Kokoro TTS engine + DSP |
| `deploy-orin-multimodal.yml` | `agx-orin` | Multimodal TTS + STT sidecar |
| `migrate-raphael-voice.yml` | All nodes | Export fine-tuned voice |

### Voice Migration Flow (`migrate-raphael-voice.yml`)

1. **Export on `thinkpad-p53`**: Finds the latest PyTorch Lightning `.ckpt` checkpoint, exports it to ONNX format as `raphael.onnx` + `raphael.onnx.json` into `/opt/raphael-tts/exported/`.
2. **Fetch to staging**: Copies exported files to `ai-master` at `/tmp/raphael-voice/`.
3. **Deploy to `agx-orin`**: Copies files to `/opt/raphael-multimodal/tts/voices/`, restarts `raphael-tts` systemd unit, then polls `http://localhost:8880/health` (up to 5 retries) to confirm the voice loaded.
4. **Retire legacy**: Stops and disables `raphael-tts` on both `thinkpad-p53` and `pi4-worker-01` (the fine-tuned voice now lives exclusively on `agx-orin`).

### Port & Service Map

- **Port 8880** – TTS HTTP API on `agx-orin` (Kokoro) and `thinkpad-p53` (Piper)
- **Systemd `raphael-tts`** – Active on `agx-orin` only (legacy services retired elsewhere)
- **Systemd `raphael-stt`** – Active on `agx-orin`, user `maynard`

### Data Flow Summary

```
User Request → POST :8880/v1/audio/speech
  → agx-orin Kokoro engine (voice alias mapping)
  → apply_raphael_dsp (stereo PCM, EQ)
  → WAV response returned to caller
```

The pipeline ensures that fine-tuned voice models are trained on GPU hardware (`thinkpad-p53`), exported to portable ONNX format, and deployed to the always-on inference node (`agx-orin`) with zero-downtime service restart and health verification.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 08:58 AM EST.*
