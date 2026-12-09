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

The TTS sidecar synthesizes speech from text using **Kokoro-82M**, an ONNX-exported neural TTS model. What makes Raphael's voice distinctive is a **mathematically fitted DSP layer** (`raphael_dsp.json`) applied post-synthesis:

- **Pitch lift** (1.08×) — subtly raises the fundamental frequency
- **Pre-emphasis** (0.085) — adds crispness to consonants
- **Three-tap delay** (8.0, 15.5, 24.0 ms with gains 0.315, 0.216, 0.128) — creates a sense of space
- **Stereo widening** (6.8 ms) — adds subtle stereo spread

The server lazily loads the Kokoro engine and DSP config on first request, then keeps them in memory.

- **Endpoint:** `POST /v1/audio/speech` (OpenAI-compatible)
- **Health:** `GET /health`
- **Config reference:** `TTS_URL` in `config.py` points to `http://{ORIN_NANO_HOST}:8880/v1/audio/speech`

### Legacy Piper TTS (Retired)

Earlier deployments used **Piper** with the `en_US-amy-medium` ONNX voice on `thinkpad-p53` and `pi4-worker-01`. The `migrate-raphael-voice.yml` playbook explicitly **stops and disables** the legacy `raphael-tts` systemd service on both nodes. These are no longer active.

### Autonomous Voice Optimizer

A nightly **GPT-SoVITS** training job runs on `orin-nano` via a systemd oneshot service (`raphael-tts-nightly-train.service`) triggered by a timer at **03:00 AM daily**. It runs `autonomous_voice_optimizer.py` from `/opt/raphael-tts-dataset/train_sage/` and has passwordless sudo to restart `raphael-tts` and `gpt-sovits-backend` services.

---

## 3. How It's Deployed & Wired Together

### Deployment Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-multimodal.yml` | `agx-orin` | Initial STT + TTS + Vision deploy |
| `deploy-orin-kokoro.yml` | `agx-orin` | Kokoro-82M TTS with DSP |
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` | Promote STT/TTS/RAG to Orin Nano |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS nightly training |

### Data Flow

1. **Raphael orchestrator** calls `STT_URL` (`:8001`) with an uploaded audio file → gets back transcription text.
2. **Raphael orchestrator** calls `TTS_URL` (`:8880`) with text → gets back WAV audio bytes.
3. The Kokoro server applies `apply_raphael_dsp()` to the raw audio array before returning it — pitch shifting, pre-emphasis, multi-tap reverb, and stereo widening all happen in NumPy before the WAV is encoded.

### Key File Paths on `orin-nano`

- **STT server:** `/opt/raphael-multimodal/stt/server.py`
- **TTS server:** `/opt/raphael-multimodal/tts/server.py`
- **Kokoro model:** `/opt/raphael-multimodal/tts/kokoro/kokoro-v1.0.onnx`
- **Voices bundle:** `/opt/raphael-multimodal/tts/kokoro/voices-v1.0.bin`
- **DSP config:** `/opt/raphael-multimodal/tts/kokoro/raphael_dsp.json`
- **Shared venv:** `/opt/raphael-multimodal/venv`

### Systemd Units

- `raphael-tts` — the TTS sidecar service (restarted after voice migration)
- `raphael-tts-nightly-train.service` — oneshot GPT-SoVITS optimizer, triggered by `raphael-tts-nightly-train.timer` at 03:00 daily

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 01:38 PM EST.*
