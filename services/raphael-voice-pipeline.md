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
- Piper voice model in `/opt/raphael-tts/models/`
- CLI synthesis wrapper `/opt/raphael-tts/scripts/raphael_speak.py`
- Reference audio extractor `/opt/raphael-tts/scripts/extract_ref.sh`

---

## 2. What Each Service Does (Plain English)

| Service | Node | Purpose |
|---------|------|---------|
| `raphael-tts` | `agx-orin` | Kokoro HTTP TTS on `:8880` |
| `raphael-stt` | `agx-orin` | Whisper STT sidecar |
| Piper server | `thinkpad-p53` | GPU-accelerated TTS on `:8880` |
| `raphael_speak.py` | `worker-01` | CLI-only synthesis |

- **`raphael-tts` (agx-orin):** A FastAPI server that accepts POST requests at `/v1/audio/speech`. It maps voice names (`great_sage`, `raphael`, `amy`, `af_aoede`) to Kokoro's `af_aoede` voice, synthesizes at speed 0.96, applies stereo DSP post-processing via `apply_raphael_dsp`, and returns a WAV response. A `/health` endpoint confirms voice loaded status.
- **`raphael-stt` (agx-orin):** Runs faster-whisper as a systemd service under user `maynard`, providing speech-to-text transcription as a sidecar to the TTS pipeline.
- **Piper server (thinkpad-p53):** A `ThreadingHTTPServer` that loads the `en_US-amy-medium` ONNX model with CUDA GPU acceleration, converts text to phoneme IDs via `espeak-ng`, runs inference, and streams audio.
- **`raphael_speak.py` (worker-01):** A lightweight Python script using native ONNX Runtime and espeak-ng for on-device synthesis without a persistent HTTP server.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks & Data Flow

| Playbook | Target | Function |
|----------|--------|----------|
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Full TTS server + venv |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Native Alpine CLI |
| `deploy-orin-kokoro.yml` | `agx-orin` | Kokoro TTS engine |
| `deploy-orin-multimodal.yml` | `agx-orin` | Multimodal + STT |
| `migrate-raphael-voice.yml` | All nodes | Export & deploy |

### Voice Migration Flow (`migrate-raphael-voice.yml`)

1. **Export on `thinkpad-p53`:** Finds the latest PyTorch Lightning `.ckpt` checkpoint, exports it to ONNX format as `raphael.onnx` via `piper.train.export_onnx`, and copies the config JSON alongside it.
2. **Stage to controller:** Fetches both files to `/tmp/raphael-voice/` on the Ansible control node.
3. **Deploy to `agx-orin`:** Copies `raphael.onnx` + `.json` into `/opt/raphael-multimodal/tts/voices/`, restarts `raphael-tts`, then polls `http://localhost:8880/health` (up to 5 retries) to confirm the voice loaded.
4. **Retire legacy:** Stops and disables `raphael-tts` on both `thinkpad-p53` and `worker-01` to prevent stale services.

### Ports & Systemd Units

- **Port 8880** – TTS HTTP endpoint on both `thinkpad-p53` and `agx-orin`
- **`raphael-tts.service`** – systemd unit on `agx-orin` (Type=simple, user `maynard`)
- **`raphael-stt.service`** – systemd unit on `agx-orin` (Type=simple, user `maynard`, after `network.target`)

### Directory Layout

- `/opt/raphael-tts/` – Shared structure (`models/`, `refs/`, `output/`, `scripts/`)
- `/opt/piper/voices/` – Base ONNX model on `thinkpad-p53`
- `/opt/piper/venv/` – Python venv with GPU runtime
- `/opt/raphael-multimodal/tts/voices/` – Fine-tuned voice on `agx-orin`
- `/opt/raphael-tts/exported/` – Exported ONNX artifacts on `thinkpad-p53`

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 02:33 PM EST.*
