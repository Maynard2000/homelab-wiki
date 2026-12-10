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

| Service | Purpose |
|---------|---------|
| `raphael-tts` (agx-orin) | Primary TTS endpoint; Kokoro engine + DSP |
| `raphael-stt` (agx-orin) | Speech-to-text via faster-whisper |
| `server.py` (thinkpad-p53) | GPU-accelerated Piper TTS HTTP API |
| `raphael_speak.py` (pi4) | CLI-only synthesis, no HTTP server |

**`raphael-tts` on `agx-orin`** is the production voice endpoint. It exposes `POST /v1/audio/speech`, accepts text input, runs it through the Kokoro engine (voice `af_aoede` mapped from aliases like `great_sage`, `raphael`, `amy`), applies Raphael-specific DSP (stereo widening, EQ), and returns a WAV file. A `/health` endpoint confirms the voice model is loaded.

**`raphael-stt` on `agx-orin`** runs faster-whisper as a sidecar, providing speech-to-text transcription. It runs under user `maynard` and starts after `network.target`.

**`server.py` on `thinkpad-p53`** is the training/validation TTS server. It loads the base `en_US-amy-medium` model via ONNX Runtime with CUDA, converts text to phoneme IDs using `espeak-ng`, runs inference, and serves audio over HTTP on port 8880.

**`raphael_speak.py` on `pi4-worker-01`** is a lightweight CLI wrapper—no HTTP server, no systemd unit. It uses native Alpine ONNX Runtime packages for on-device synthesis when network access to the main servers isn't available.

---

## 3. How It's Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target | Function |
|----------|--------|----------|
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Full TTS server + training env |
| `deploy_raphael_tts_alpine.yml` | `pi4-worker-01` | Lightweight CLI synthesis |
| `deploy-orin-kokoro.yml` | `agx-orin` | Kokoro TTS + DSP |
| `deploy-orin-multimodal.yml` | `agx-orin` | Multimodal (TTS + STT) |
| `migrate-raphael-voice.yml` | All nodes | Export fine-tuned voice |

### Voice Migration Flow (`migrate-raphael-voice.yml`)

This is the critical end-to-end pipeline that moves a fine-tuned voice from training to production:

1. **Export on `thinkpad-p53`**: Finds the latest PyTorch Lightning checkpoint (`.ckpt`), exports it to ONNX format as `raphael.onnx` using `piper.train.export_onnx`, and copies the config alongside it.
2. **Stage to controller**: Fetches `raphael.onnx` + `raphael.onnx.json` to `/tmp/raphael-voice/` on the Ansible control node.
3. **Deploy to `agx-orin`**: Copies both files into `/opt/raphael-multimodal/tts/voices/`, restarts `raphael-tts`, then polls `http://localhost:8880/health` (up to 5 retries) to confirm the voice loaded.
4. **Retire legacy services**: Stops and disables `raphael-tts` on both `thinkpad-p53` and `pi4-worker-01`—the fine-tuned voice replaces the base model everywhere.

### Ports & Data Flow

- **Port 8880** – TTS HTTP API on both `thinkpad-p53` and `agx-orin`. Clients POST text, receive WAV audio.
- **Kokoro voice aliasing** – On `agx-orin`, requests for `great_sage`, `raphael`, `amy`, or `af_aoede` all resolve to the `af_aoede` Kokoro voice, ensuring consistent output regardless of which name the caller uses.
- **DSP chain** – After Kokoro generates mono samples, `apply_raphael_dsp()` converts to stereo PCM (2-channel, 16-bit) before writing the WAV response.
- **Model download** – Both Ubuntu and Alpine playbooks use base64-encoded HuggingFace URLs to fetch the `en_US-amy-medium` ONNX model, avoiding clipboard/terminal path stripping issues.

### Systemd Units on `agx-orin`

- **`raphael-tts.service`** – Type `simple`, runs the Kokoro-backed FastAPI server. Restarted automatically after voice migration.
- **`raphael-stt.service`** – Type `simple`, user `maynard`, `After=network.target`. Runs faster-whisper for transcription sidecar duties.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 10:04 PM EST.*
