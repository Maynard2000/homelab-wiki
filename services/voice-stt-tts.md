# Service Deep-Dive: Speech-to-Text (STT) & Text-to-Speech (TTS)

## Overview

The homelab's voice pipeline gives Raphael the ability to **hear** (STT) and **speak** (TTS). Both capabilities run as FastAPI sidecar services on the Orin Nano (`192.168.1.116`), with historical deployments also on the AGX Orin (`192.168.1.128`). The services expose OpenAI-compatible endpoints so the rest of the stack can call them with standard client libraries.

---

## 1. What Is Installed & Configured

| Component | Engine | Host (`IP`) | Port |
|---|---|---|---|
| **STT** | faster-whisper (`small.en`, int8) | `orin-nano` (`192.168.1.116`) | 8001 |
| **TTS (primary)** | Kokoro-82M ONNX + fitted DSP | `orin-nano` (`192.168.1.116`) | 8880 |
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

The TTS sidecar synthesizes speech from text using **Kokoro-82M**, an ONNX-exported neural TTS model. What makes it "Raphael's voice" is a **mathematically fitted DSP layer** (`raphael_dsp.json`) applied post-synthesis:

- **Pitch lift** (1.08×) — resamples the waveform to raise pitch slightly
- **Pre-emphasis** (0.085) — boosts high-frequency crispness
- **3-tap reverb** at 8.0 / 15.5 / 24.0 ms with graduated gains — adds spatial depth
- **Stereo widening** (6.8 ms) — creates a subtle stereo image

The server lazily loads the Kokoro engine and DSP config on first request, then caches them in memory.

- **Endpoint:** `POST /v1/audio/speech` (OpenAI-compatible)
- **Health:** `GET /health`
- **Config reference:** `TTS_URL` in `config.py` points to `http://{ORIN_NANO_HOST}:8880/v1/audio/speech`

### Legacy Piper TTS (Retired)

Earlier deployments used **Piper** with the `en_US-amy-medium` ONNX voice on `thinkpad-p53` and `pi4-worker-01`. The `migrate-raphael-voice.yml` playbook explicitly **stops and disables** the legacy `raphael-tts` systemd service on both nodes. These are no longer active.

### Autonomous Voice Optimizer

A nightly **GPT-SoVITS** training job runs on `orin-nano` via the `raphael-tts-nightly-train` systemd oneshot service (triggered by a 03:00 AM timer). It uses `autonomous_voice_optimizer.py` to fine-tune voice quality. A sudoers rule (`/etc/sudoers.d/raphael-tts-train`) grants `maynard` passwordless control over `gpt-sovits-backend` and `raphael-tts` services only.

---

## 3. How It Is Deployed & Wired Together

### Deployment Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-multimodal.yml` | `agx-orin` | Original STT+TTS+Vision deploy |
| `deploy-orin-kokoro.yml` | `agx-orin` | Kokoro-82M TTS with DSP |
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` | Full Tier-0 migration |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS optimizer |

### Key Data Flows

1. **STT request:** Client POSTs audio → `orin-nano:8001` → faster-whisper transcribes → returns text JSON
2. **TTS request:** Client POSTs text → `orin-nano:8880` → Kokoro synthesizes → DSP post-processing → returns WAV bytes
3. **Nightly training:** Timer fires at 03:00 → `autonomous_voice_optimizer.py` runs → restarts `raphael-tts` with improved model

### File Layout on `orin-nano`

- `/opt/raphael-multimodal/stt/server.py` — STT FastAPI app
- `/opt/raphael-multimodal/tts/server.py` — TTS FastAPI app
- `/opt/raphael-multimodal/tts/kokoro/kokoro-v1.0.onnx` — model weights
- `/opt/raphael-multimodal/tts/kokoro/voices-v1.0.bin` — voice embeddings
- `/opt/raphael-multimodal/tts/kokoro/raphael_dsp.json` — DSP parameters
- `/opt/raphael-multimodal/venv/` — shared Python environment

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 08:09 PM EST.*
