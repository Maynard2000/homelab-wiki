# Raphael Voice Pipeline – End-to-End Voice Orchestration

## Overview

The Raphael Voice Pipeline is a multi-node, Ansible-driven system that trains, fine-tunes, exports, and deploys a custom neural TTS voice for the homelab assistant. It leverages the **Piper** TTS framework, **ONNX Runtime**, and **Kokoro** to produce speech synthesis across heterogeneous hardware. The pipeline is fully automated via Ansible playbooks stored in `homelab-iac`.

---

## 1. What Is Installed & Configured

| Node | Role |
|------|------|
| `thinkpad-p53` | Training, export, TTS HTTP server |
| `agx-orin` | Kokoro TTS, fine-tuned voice, STT sidecar |
| `worker-01` | Lightweight CLI synthesis (Alpine) |

> **Note:** `worker-01` was previously named `pi4-worker-01`; it has been renamed in telemetry, triage, and inventory (commit `da25942`).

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
- Piper base voice model in `/opt/raphael-tts/models/`
- Synthesis wrapper (`/opt/raphael-tts/scripts/raphael_speak.py`)
- Reference audio extractor (`/opt/raphael-tts/scripts/extract_ref.sh`)

---

## 2. What Each Service Does (Plain English)

- **Piper TTS Server (`thinkpad-p53`):** A Python HTTP server that loads the `en_US-amy-medium` ONNX model via `onnxruntime` (GPU-accelerated with CUDA fallback). It converts text to phoneme IDs using `espeak-ng`, runs inference, and returns WAV audio. This is the primary training and experimentation node.

- **Kokoro TTS (`agx-orin`):** A higher-fidelity TTS engine running on the Jetson Orin. It accepts requests at `/v1/audio/speech`, maps voice aliases (`great_sage`, `raphael`, `amy` → `af_aoede`), synthesizes at 0.96× speed, applies custom DSP post-processing (`apply_raphael_dsp`), and returns stereo 16-bit WAV. The `raphael-tts` systemd unit keeps it alive.

- **STT Sidecar (`agx-orin`):** A faster-whisper speech-to-text service running as the `raphael-stt` systemd unit under user `maynard`. It provides transcription capability alongside TTS for full voice interaction.

- **CLI Synthesis (`worker-01`):** A lightweight Alpine node for on-device speech generation without a persistent HTTP server. The `raphael_speak.py` script runs ONNX inference directly. The `extract_ref.sh` script pulls reference audio from YouTube, normalizes it with ffmpeg (highpass/lowpass/loudnorm), and saves a clean 22050 Hz mono WAV for voice cloning reference.

---

## 3. How It's Deployed & Wired Together

### Deployment Flow

```
homelab-iac/
├── playbooks/
│   ├── deploy_raphael_tts_ubuntu.yml   → thinkpad-p53
│   ├── deploy_raphael_tts_alpine.yml   → worker-01
│   ├── deploy-orin-kokoro.yml          → agx-orin
│   ├── deploy-orin-multimodal.yml      → agx-orin
│   └── migrate-raphael-voice.yml       → all nodes
```

### Voice Migration Pipeline (`migrate-raphael-voice.yml`)

This three-play playbook handles the full lifecycle:

1. **Export on `thinkpad-p53`:** Finds the newest PyTorch Lightning checkpoint (`.ckpt`), exports it to `raphael.onnx` via `piper.train.export_onnx`, copies the config JSON alongside it, and fetches both files to `/tmp/raphael-voice/` on the control node.

2. **Deploy to `agx-orin`:** Copies `raphael.onnx` + `raphael.onnx.json` into `/opt/raphael-multimodal/tts/voices/`, restarts the `raphael-tts` systemd service, then polls `http://localhost:8880/health` (up to 5 retries) to confirm the voice loaded.

3. **Retire legacy on `worker-01`:** Stops and disables any leftover `raphael-tts` service (idempotent, `ignore_unreachable`).

### Key Ports & Endpoints

| Service | Endpoint | Port |
|---------|----------|------|
| Piper TTS (`thinkpad-p53`) | `/opt/piper/server.py` | 8880 |
| Kokoro TTS (`agx-orin`) | `/v1/audio/speech` | 8880 |
| Kokoro Health (`agx-orin`) | `/health` | 8880 |

### Systemd Units

- **`raphael-tts.service`** – Runs the TTS HTTP server (Kokoro on `agx-orin`). Restarted after voice migration.
- **`raphael-stt.service`** – Runs faster-whisper STT sidecar on `agx-orin` as user `maynard`, starts after `network.target`.

### Data Flow Summary

1. Training data and reference audio are prepared on `thinkpad-p53` (via `extract_ref.sh` or manual upload).
2. PyTorch Lightning fine-tuning produces `.ckpt` checkpoints in `/opt/piper/piper-repo/lightning_logs/`.
3. `migrate-raphael-voice.yml` exports the best checkpoint → ONNX → deploys to `agx-orin`.
4. `agx-orin` serves the fine-tuned voice via Kokoro with DSP post-processing on port 8880.
5. `worker-01` runs the base Piper model locally for lightweight/offline synthesis.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 03:19 AM EST.*
