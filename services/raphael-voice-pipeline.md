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

## 2. What Each Service Does in Plain English

### TTS HTTP Server (port 8880)

All nodes expose a `/v1/audio/speech` endpoint. A client POSTs JSON with an `input` text field and optional `voice` name. The server returns a WAV audio stream.

- **`thinkpad-p53`**: Uses ONNX Runtime with CUDA GPU acceleration. Text is phonemized via `espeak-ng`, converted to phoneme IDs, and fed through the Piper ONNX model.
- **`agx-orin`**: Uses the Kokoro engine. Voice aliases (`great_sage`, `raphael`, `amy`) all map to `af_aoede`. Output is post-processed through `apply_raphael_dsp` for stereo 16-bit PCM at the model's native sample rate.
- **`pi4-worker-01`**: CLI-only synthesis via `raphael_speak.py` using native ONNX Runtime (CPU). No HTTP server—invoked directly from scripts.

### STT Sidecar (`raphael-stt` on `agx-orin`)

A faster-whisper speech-to-text service running as a systemd unit under user `maynard`. Provides transcription capability to complement the TTS pipeline.

### Reference Audio Extractor (`pi4-worker-01`)

The `extract_ref.sh` script uses `yt-dlp` to pull a specific YouTube segment, then applies ffmpeg filtering (highpass 120 Hz, lowpass 8 kHz, loudness normalization) to produce a clean 22050 Hz mono reference clip for voice cloning experiments.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target | Purpose |
|----------|--------|---------|
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Full TTS server + training env |
| `deploy_raphael_tts_alpine.yml` | `pi4-worker-01` | Lightweight CLI synthesis |
| `deploy-orin-kokoro.yml` | `agx-orin` | Kokoro TTS engine |
| `deploy-orin-multimodal.yml` | `agx-orin` | Multimodal + STT sidecar |
| `migrate-raphael-voice.yml` | All nodes | Export & redistribute fine-tuned voice |

### Voice Migration Flow (`migrate-raphael-voice.yml`)

1. **Export on `thinkpad-p53`**: Finds the latest PyTorch Lightning `.ckpt` checkpoint (excluding the base model), exports it to ONNX format as `raphael.onnx` via `piper.train.export_onnx`.
2. **Fetch to staging**: Copies `raphael.onnx` + `raphael.onnx.json` to `/tmp/raphael-voice/` on the control node.
3. **Deploy to `agx-orin`**: Copies files to `/opt/raphael-multimodal/tts/voices/`, restarts `raphael-tts` systemd unit, then polls `http://localhost:8880/health` (up to 5 retries) to confirm the voice loaded.
4. **Retire legacy services**: Stops and disables `raphael-tts` on both `thinkpad-p53` and `pi4-worker-01`.

### Systemd Units

- **`raphael-tts`** (on `agx-orin`): Keeps the Kokoro/multimodal TTS server alive on port 8880.
- **`raphael-stt`** (on `agx-orin`): Runs faster-whisper under user `maynard`, started after `network.target`.

### Data Flow Summary

```
Text Input → POST /v1/audio/speech (port 8880)
  → Kokoro engine (agx-orin) OR ONNX Runtime (thinkpad-p53)
  → apply_raphael_dsp (agx-orin only)
  → WAV response to client
```

The fine-tuned voice originates from training on `thinkpad-p53`, gets exported to ONNX, and is distributed to `agx-orin` for production inference—ensuring the GPU-heavy training node can be repurposed while the Jetson handles always-on speech synthesis.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 06:19 PM EST.*
