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
- CLI synthesis wrapper (`raphael_speak.py`) – no HTTP server
- Reference audio extractor script (`extract_ref.sh`) for YouTube clip processing

---

## 2. What Each Service Does (Plain English)

### TTS HTTP Server (`/opt/piper/server.py` on `thinkpad-p53`)

A lightweight Python HTTP server that accepts text via POST, converts it to phoneme IDs using `espeak-ng`, runs inference through ONNX Runtime (GPU-accelerated via `CUDAExecutionProvider`), and returns a WAV audio stream. It listens on port **8880** and exposes:

- `GET /health` – returns status and whether the voice model is loaded
- `POST /v1/audio/speech` – accepts `{"input": "text"}`, returns `audio/wav`

### Kokoro TTS + Fine-Tuned Voice (`agx-orin`)

The production voice endpoint. Uses the fine-tuned `raphael.onnx` model (exported from PyTorch Lightning checkpoints on `thinkpad-p53`) served through a Kokoro-backed HTTP API. The same `/v1/audio/speech` interface is maintained for compatibility. DSP post-processing (`apply_raphael_dsp`) applies pitch and prosody shaping to match the Great Sage character profile.

### STT Sidecar (`raphael-stt` on `agx-orin`)

A faster-whisper speech-to-text service running as a systemd unit under user `maynard`. Converts incoming audio to text for the assistant's input pipeline. Runs independently of the TTS service.

### CLI Synthesis (`worker-01`)

A zero-server, script-based approach. `raphael_speak.py` invokes ONNX Runtime directly with `espeak-ng` phonemization, pipes output through `ffmpeg` for playback. Used for lightweight tasks or testing without a persistent service.

### Reference Audio Extractor (`worker-01`)

`extract_ref.sh` uses `yt-dlp` to download a specific YouTube segment, then applies `ffmpeg` filtering (highpass 120 Hz, lowpass 8 kHz, loudness normalization) to produce a clean 22 kHz mono reference clip for voice cloning or similarity benchmarking.

---

## 3. How It's Deployed & Wired Together

### Deployment Flow

```
┌─────────────────┐    Ansible     ┌─────────────────┐
│  homelab-iac/   │ ──────────────▶│  thinkpad-p53   │
│  playbooks/     │                │  (train/export)  │
└─────────────────┘                └────────┬────────┘
                                            │ migrate-raphael-voice.yml
                                            │ fetch → copy
                                            ▼
                                   ┌─────────────────┐
                                   │    agx-orin      │
                                   │  (production TTS)│
                                   └─────────────────┘
```

### Key Ports & Endpoints

| Service | Host | Port | Protocol |
|---------|------|------|----------|
| TTS HTTP | `thinkpad-p53` | 8880 | HTTP |
| TTS HTTP | `agx-orin` | 8880 | HTTP |
| STT Sidecar | `agx-orin` | (internal) | systemd |

### Systemd Units

- **`raphael-tts.service`** (agx-orin) – `Type=simple`, runs the Kokoro/Piper HTTP server, auto-restarts on failure
- **`raphael-stt.service`** (agx-orin) – `Type=simple`, `User=maynard`, runs faster-whisper sidecar

### Voice Migration Playbook (`migrate-raphael-voice.yml`)

This three-phase playbook handles the full lifecycle:

1. **Export on `thinkpad-p53`**: Finds the latest PyTorch Lightning `.ckpt` checkpoint, exports it to ONNX format via `piper.train.export_onnx`, copies the config JSON alongside it, then fetches both files to the Ansible control node (`/tmp/raphael-voice/`)
2. **Deploy to `agx-orin`**: Copies `raphael.onnx` + `raphael.onnx.json` to `/opt/raphael-multimodal/tts/voices/`, restarts `raphael-tts`, then polls `/health` until it returns 200
3. **Retire legacy**: Stops and disables `raphael-tts` on both `thinkpad-p53` and `worker-01` (idempotent, `failed_when: false`)

### Data Flow (Runtime)

1. Client sends text → `POST /v1/audio/speech` on `agx-orin:8880`
2. Kokoro engine loads `raphael.onnx`, runs inference
3. DSP post-processing applies pitch/prosody shaping
4. WAV bytes returned to client
5. Pre-cached Great Sage openers (10 canonical markers) served from `/static/openers/` at 0 ms latency with 380 ms cadence pause before body synthesis

### Ansible Playbook Inventory

| Playbook | Target | Purpose |
|----------|--------|---------|
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Full TTS server + training env |
| `deploy-orin-kokoro.yml` | `agx-orin` | Kokoro TTS engine |
| `deploy-orin-multimodal.yml` | `agx-orin` | Multimodal (TTS + STT) |
| `deploy_raphael_tts_alpine.yml

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 04:20 AM EST.*
