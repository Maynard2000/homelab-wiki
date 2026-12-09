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

The primary TTS engine is **Kokoro-82M**, an ONNX-exported neural speech model. Raw Kokoro output is post-processed through a **fitted DSP chain** (the "Great Sage Crystalline DSP") that applies:

- **Pitch lift** (1.08×) — raises the fundamental frequency slightly
- **Pre-emphasis** (0.085) — boosts high-frequency consonants for crispness
- **Three-tap reverb** at 8.0 ms, 15.5 ms, and 24.0 ms with gains 0.315, 0.216, 0.128 — adds subtle spatial depth
- **Stereo widening** at 6.8 ms — creates a sense of dimensionality

The DSP parameters are stored in `/opt/raphael-multimodal/tts/kokoro/raphael_dsp.json` (MSE loss: 0.201). The server lazily loads the Kokoro engine and DSP config on first request.

- **Endpoint:** `POST /v1/audio/speech` (OpenAI-compatible)
- **Health:** `GET /health`
- **Config reference:** `TTS_URL` in `config.py` points to `http://{ORIN_NANO_HOST}:8880/v1/audio/speech`

### Legacy TTS (Piper) — Retired

Piper with the `en_US-amy-medium` voice was previously deployed on `thinkpad-p53` and `pi4-worker-01`. The `migrate-raphael-voice.yml` playbook **stops and disables** the legacy `raphael-tts` systemd service on both nodes. A fine-tuned checkpoint was exported to ONNX and copied to the AGX Orin's voices directory, but Kokoro is now the primary engine.

### Nightly Voice Training — GPT-SoVITS

An autonomous voice optimizer runs daily at **03:00 AM** on the Orin Nano via `raphael-tts-nightly-train.timer`. It uses a GPT-SoVITS venv at `/opt/gpt-sovits/venv` and training data at `/opt/raphael-tts-dataset/train_sage`. The optimizer can restart both `gpt-sovits-backend` and `raphael-tts` services via passwordless sudo (scoped in `/etc/sudoers.d/raphael-tts-train`).

---

## 3. How It Is Deployed & Wired Together

### Deployment Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-multimodal.yml` | `agx-orin` | Initial STT + TTS + Vision sidecars |
| `deploy-orin-kokoro.yml` | `agx-orin` | Kokoro-82M + DSP TTS server |
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` | Tier-0 promotion to Orin Nano |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS nightly optimizer |
| `migrate-raphael-voice.yml` | `thinkpad-p53` → `agx-orin` | Export fine-tuned voice, retire legacy |

### Key File Paths on Orin Nano

- **STT server:** `/opt/raphael-multimodal/stt/server.py`
- **TTS server:** `/opt/raphael-multimodal/tts/server.py`
- **Kokoro model:** `/opt/raphael-multimodal/tts/kokoro/kokoro-v1.0.onnx`
- **Voices bundle:** `/opt/raphael-multimodal/tts/kokoro/voices-v1.0.bin`
- **DSP config:** `/opt/raphael-multimodal/tts/kokoro/raphael_dsp.json`
- **Shared venv:** `/opt/raphael-multimodal/venv`

### Data Flow

1. **Audio in** → STT sidecar (`:8001`) transcribes via faster-whisper → text returned to orchestrator
2. **Text out** → TTS sidecar (`:8880`) synthesizes via Kokoro-82M → DSP post-processing applied → WAV bytes returned
3. **Nightly** → GPT-SoVITS optimizer retrains voice model → restarts TTS service to pick up improvements

### Systemd Units

- `raphael-tts-nightly-train.service` — oneshot unit triggered by timer at 03:00 daily
- `raphael-tts` — the TTS server service (restarted after voice migration/training)
- `gpt-sovits-backend` — the GPT-SoVITS inference backend used during training

### Config Wiring (`config.py`)

- `STT_URL` → `http://192.168.1.116:8001/v1/audio/transcriptions`
- `TTS_URL` → `http://192.168.1.116:8880/v1/audio/speech`

Both use the `ORIN_NANO_HOST` environment variable (default `192.168.1.116`), making it straightforward to redirect to a different node if needed.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 07:25 AM EST.*
