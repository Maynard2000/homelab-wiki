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

The TTS sidecar synthesizes speech from text using **Kokoro-82M**, an ONNX-exported model, layered with a **mathematically fitted DSP chain** ("Great Sage Crystalline DSP") that applies pitch lift, pre-emphasis, multi-tap reverb, and stereo widening to give Raphael a distinctive voice character.

- **Endpoint:** `POST /v1/audio/speech` (OpenAI-compatible)
- **Health:** `GET /health`
- **Config reference:** `TTS_URL` in `config.py` points to `http://{ORIN_NANO_HOST}:8880/v1/audio/speech`

**DSP parameters** (stored in `/opt/raphael-multimodal/tts/kokoro/raphael_dsp.json`):

- `pitch_lift`: 1.08
- `pre_emphasis`: 0.085
- `taps_ms`: [8.0, 15.5, 24.0]
- `gains`: [0.315, 0.2163, 0.1275]
- `stereo_ms`: 6.8
- `mse_loss`: 0.20101

### Legacy TTS (Piper) — Retired

Earlier deployments used **Piper** with the `en_US-amy-medium` voice on `thinkpad-p53` and `pi4-worker-01`. The `migrate-raphael-voice.yml` playbook explicitly **stops and disables** `raphael-tts` on both nodes. These services are no longer active.

### Nightly Voice Training — Timer at 03:00

An **autonomous voice optimizer** (`autonomous_voice_optimizer.py`) runs nightly via the `raphael-tts-nightly-train` systemd timer on the Orin Nano. It uses GPT-SoVITS to refine voice quality. A dedicated sudoers rule (`/etc/sudoers.d/raphael-tts-train`) grants `maynard` passwordless control over only `gpt-sovits-backend` and `raphael-tts` services.

---

## 3. How It Is Deployed & Wired Together

### Deployment Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-multimodal.yml` | `agx-orin` | Original STT+TTS+Vision deploy |
| `deploy-orin-kokoro.yml` | `agx-orin` | Kokoro-82M TTS with DSP |
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` | Full Tier-0 migration |
| `nightly-tts-train.yml` | `orin-nano` | Voice optimizer timer |
| `migrate-raphael-voice.yml` | `thinkpad-p53` → `agx-orin` | Fine-tuned voice export |

### Data Flow

1. **Audio in** → `POST /v1/audio/transcriptions` on port **8001** → faster-whisper transcribes → text returned to caller.
2. **Text out** → `POST /v1/audio/speech` on port **8880** → Kokoro-82M generates raw audio → DSP chain applies pitch/reverb/stereo → WAV bytes returned.

### Key File Paths on Orin Nano

- **STT server:** `/opt/raphael-multimodal/stt/server.py`
- **TTS server:** `/opt/raphael-multimodal/tts/server.py`
- **Kokoro model:** `/opt/raphael-multimodal/tts/kokoro/kokoro-v1.0.onnx`
- **Voices bundle:** `/opt/raphael-multimodal/tts/kokoro/voices-v1.0.bin`
- **DSP config:** `/opt/raphael-multimodal/tts/kokoro/raphael_dsp.json`
- **Shared venv:** `/opt/raphael-multimodal/venv`

### Systemd Units

- **`raphael-tts`** — main TTS service (port 8880)
- **`raphael-tts-nightly-train`** — oneshot service triggered by timer at 03:00 daily
- **`gpt-sovits-backend`** — GPT-SoVITS inference backend used during training

### Python Dependencies (shared venv)

- `fastapi`, `uvicorn[standard]`, `python-multipart` — HTTP layer
- `faster-whisper` — STT engine
- `kokoro-onnx`, `onnxruntime` — TTS engine
- `soundfile`, `numpy` — audio I/O and DSP math

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 01:14 AM EST.*
