# Service Deep-Dive: Speech-to-Text (STT) & Text-to-Speech (TTS)

## Overview

The homelab's voice pipeline gives Raphael the ability to **hear** (STT) and **speak** (TTS). Both capabilities run as FastAPI sidecar services on the Orin Nano (`192.168.1.116`), with historical deployments also on the AGX Orin (`192.168.1.128`). The services expose OpenAI-compatible endpoints so the rest of the stack can call them with standard client libraries.

---

## 1. What Is Installed & Configured

| Component | Engine | Host | Port |
|---|---|---|---|
| **STT** | faster-whisper (`small.en`, int8) | `orin-nano` (`192.168.1.116`) | **8001** |
| **TTS (primary)** | Kokoro-82M ONNX + fitted DSP | `orin-nano` (`192.168.1.116`) | **8880** |
| **TTS (legacy)** | Piper `en_US-amy-medium` ONNX | `thinkpad-p53` / `pi4-worker-01` | varies |
| **Voice training** | GPT-SoVITS autonomous optimizer | `orin-nano` (`192.168.1.116`) | — |

All services live under `/opt/raphael-multimodal/` with a shared Python venv at `/opt/raphael-multimodal/venv`.

---

## 2. What Each Service Does in Plain English

### Speech-to-Text (STT) — Port 8001

The STT sidecar accepts an audio file upload and returns a transcription. It uses **faster-whisper** running the `small.en` model at int8 precision, which balances accuracy and speed on Jetson hardware. A **homelab vocabulary prompt** is baked in so domain-specific terms (SeaweedFS, Proxmox, Tailscale, etc.) are recognized correctly rather than misheard.

- **Endpoint:** `POST /v1/audio/transcriptions` (OpenAI-compatible)
- **Health:** `GET /health` → `{"status": "ok", "node": "orin-nano", "model": "small.en"}`
- **Config reference:** `STT_URL` in `config.py` points to `http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions`

### Text-to-Speech (TTS) — Port 8880

The TTS sidecar synthesizes speech from text using the **Kokoro-82M** ONNX model. What makes it "Raphael's voice" is a custom **Great Sage DSP** post-processing chain applied to the raw audio output. The DSP parameters are mathematically fitted (MSE loss: 0.20101) and stored in `raphael_dsp.json`:

- **Pitch lift** (1.08×) — raises the fundamental frequency slightly for a brighter timbre
- **Pre-emphasis** (0.085) — boosts high-frequency consonants for crispness
- **Three-tap reverb** at 8.0 / 15.5 / 24.0 ms with gains 0.315 / 0.216 / 0.128 — adds subtle spatial depth
- **Stereo widening** (6.8 ms) — creates a sense of dimensionality

The server lazily loads the Kokoro engine and DSP config on first request, then caches them in memory.

- **Endpoint:** `POST /v1/audio/speech` (OpenAI-compatible)
- **Health:** `GET /health`
- **Config reference:** `TTS_URL` in `config.py` points to `http://{ORIN_NANO_HOST}:8880/v1/audio/speech`

### Legacy TTS (Piper) — `thinkpad-p53` & `pi4-worker-01`

Before Kokoro, Raphael used **Piper** with the `en_US-amy-medium` voice model. Two deployment paths exist:

- **Ubuntu (`thinkpad-p53`):** `deploy_raphael_tts_ubuntu.yml` installs Piper into `/opt/piper/` with a `ThreadingHTTPServer`-based Python wrapper using ONNX Runtime (CUDA if available, CPU fallback).
- **Alpine (`pi4-worker-01`):** `deploy_raphael_tts_alpine.yml` installs native Alpine packages (`py3-onnxruntime`, `espeak-ng`) into `/opt/raphael-tts/` with a standalone synthesis script.

Both legacy services have been **stopped and disabled** via `migrate-raphael-voice.yml`. The fine-tuned `raphael.onnx` checkpoint was exported from `thinkpad-p53` and copied to the AGX Orin's `/opt/raphael-multimodal/tts/voices/` directory.

### Nightly Voice Training — Orin Nano

The `nightly-tts-train.yml` playbook deploys an **autonomous voice optimizer** (`autonomous_voice_optimizer.py`) that runs daily at **03:00 AM** via a systemd timer (`raphael-tts-nightly-train.timer`). It uses GPT-SoVITS for training and has passwordless sudo rights to restart `gpt-sovits-backend` and `raphael-tts` services only.

---

## 3. How It's Deployed & Wired Together

### Deployment Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-multimodal.yml` | `agx-orin` | Original STT + TTS + Vision deploy |
| `deploy-orin-kokoro.yml` | `agx-orin` | Kokoro-82M TTS with DSP |
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` | Full Tier-0 migration (STT, Kokoro TTS, RAG) |
| `migrate-raphael-voice.yml` | `thinkpad-p53` → `agx-orin` | Export fine-tuned voice, retire legacy |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS nightly training timer |

### Data Flow

1. **Audio in** → STT server on port **8001** transcribes via faster-whisper → text returned to caller
2. **Text out** → TTS server on port **8880** synthesizes via Kokoro-82M → raw audio → DSP post-processing → WAV bytes returned
3. **Nightly** → `autonomous_voice_optimizer.py` retrains the voice model at 03:00, restarts TTS service to pick up improvements

### Key File Paths on Orin Nano

- `/opt/raphael-multimodal/stt/server.py` — STT FastAPI app
- `/opt/raphael-multimodal/tts/server.py` — Kokoro TTS FastAPI app
- `/opt/raphael-multimodal/tts/kokoro/kokoro-v1.0.onnx` — model weights
- `/opt/raphael-multimodal/tts/kokoro/voices-v1.0.bin` — voice bundle
- `/opt/raphael-multimodal/tts/kokoro/raphael_dsp.json` — DSP parameters
- `/opt/raphael-multimodal/venv/` — shared Python virtualenv

### Systemd Units

- `raphael-tts-nightly-train.service` — oneshot training job
- `raphael-tts-nightly-train.timer` — 03:00 daily trigger
- `raphael-tts` — TTS server (restarted after training)
- `gpt-sovits-backend` — GPT-SoVITS inference backend

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 04:19 AM EST.*
