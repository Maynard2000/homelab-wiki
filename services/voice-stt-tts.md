# Service Deep-Dive: Speech-to-Text (STT) & Text-to-Speech (TTS)

## Overview

The homelab's voice pipeline gives Raphael the ability to **hear** (STT) and **speak** (TTS). Both capabilities run as FastAPI sidecar services on the Orin Nano (`192.168.1.116`), with historical deployments also on the AGX Orin (`192.168.1.128`). The services expose OpenAI-compatible endpoints so the rest of the stack can call them with standard client libraries.

---

## 1. What Is Installed & Configured

| Component | Engine | Host (`IP`) | Port |
|---|---|---|---|
| **STT** | faster-whisper (`small.en`, int8) | `orin-nano` (`192.168.1.116`) | 8001 |
| **TTS (primary)** | Kokoro-82M ONNX + fitted DSP | `orin-nano` (`192.168.1.116`) | 8880 |
| **TTS (legacy)** | Piper `en_US-amy-medium` ONNX | `worker-01` | varies |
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

The TTS sidecar synthesizes speech from text using the **Kokoro-82M ONNX** model. What makes it sound like *Raphael* specifically is a custom **DSP (Digital Signal Processing) chain** applied post-synthesis. The DSP parameters are mathematically fitted (MSE loss: 0.20101) and include:

- **Pitch lift** (1.08×) — raises the fundamental frequency slightly
- **Pre-emphasis** (0.085) — adds crispness to consonants
- **Three-tap reverb** at 8.0 ms, 15.5 ms, and 24.0 ms with graduated gains (0.315, 0.2163, 0.1275) — creates a subtle sense of space
- **Stereo widening** (6.8 ms) — adds dimensionality

The server lazily loads the Kokoro engine and DSP config on first request, then keeps them in memory.

- **Endpoint:** `POST /v1/audio/speech` (OpenAI-compatible)
- **Health:** `GET /health`
- **Config reference:** `TTS_URL` in `config.py` points to `http://{ORIN_NANO_HOST}:8880/v1/audio/speech`

### Legacy TTS — Piper on Worker Nodes

A lighter-weight TTS using **Piper** with the `en_US-amy-medium` voice runs on worker nodes (`worker-01`). It uses `espeak-ng` for phonemization and `onnxruntime` for inference. This is being retired in favor of the Kokoro pipeline on Orin Nano. The `migrate-raphael-voice.yml` playbook explicitly stops and disables the legacy `raphael-tts` systemd service on `worker-01`.

### Autonomous Voice Optimizer — Nightly Training

A **GPT-SoVITS-based** voice optimizer runs nightly at **03:00 AM** on `orin-nano` via a systemd timer (`raphael-tts-nightly-train.timer`). It uses a sudoers rule (`/etc/sudoers.d/raphael-tts-train`) that grants `maynard` passwordless control over only the `gpt-sovits-backend` and `raphael-tts` services — nothing else.

---

## 3. How It's Deployed & Wired Together

### Deployment Playbooks

| Playbook | Target Host | Purpose |
|---|---|---|
| `deploy-orin-multimodal.yml` | `agx-orin` (`192.168.1.128`) | Original STT + TTS + Vision deploy |
| `deploy-orin-kokoro.yml` | `agx-orin` (`192.168.1.128`) | Kokoro-82M TTS with DSP |
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` (`192.168.1.116`) | Current production deploy |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Alpine-native Piper TTS |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Ubuntu Piper TTS server |
| `nightly-tts-train.yml` | `orin-nano` (`192.168.1.116`) | Nightly voice optimizer |

### Key File Paths on Orin Nano

- **STT server:** `/opt/raphael-multimodal/stt/server.py`
- **TTS server:** `/opt/raphael-multimodal/tts/server.py`
- **Kokoro model:** `/opt/raphael-multimodal/tts/kokoro/kokoro-v1.0.onnx`
- **Voices bundle:** `/opt/raphael-multimodal/tts/kokoro/voices-v1.0.bin`
- **DSP config:** `/opt/raphael-multimodal/tts/kokoro/raphael_dsp.json`
- **Shared venv:** `/opt/raphael-multimodal/venv`

### Data Flow

1. **Raphael's core** calls `STT_URL` (`http://192.168.1.116:8001/v1/audio/transcriptions`) with an uploaded audio file → receives transcription text.
2. **Raphael's core** calls `TTS_URL` (`http://192.168.1.116:8880/v1/audio/speech`) with text → receives synthesized WAV audio with the fitted DSP applied.
3. **Nightly timer** triggers `autonomous_voice_optimizer.py` which may restart `gpt-sovits-backend` and `raphael-tts` to apply voice improvements.

### Systemd Units

- `raphael-tts` — the TTS sidecar service (Orin Nano)
- `raphael-tts-nightly-train.service` — oneshot unit for the voice optimizer
- `raphael-tts-nightly-train.timer` — triggers at 03:00 daily

### Python Dependencies (shared venv)

- `fastapi`, `uvicorn[standard]`, `python-multipart` — HTTP layer
- `faster-whisper` — STT engine
- `kokoro-onnx`, `onnxruntime` — TTS engine
- `soundfile`, `numpy` — audio I/O

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 05:24 AM EST.*
