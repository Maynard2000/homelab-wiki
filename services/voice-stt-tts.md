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

The TTS sidecar synthesizes speech from text using **Kokoro-82M**, an ONNX-exported neural TTS model. What makes Raphael's voice distinctive is a **mathematically fitted DSP post-processing chain** (the "Great Sage Crystalline DSP") applied to the raw Kokoro output. This DSP applies:

- **Pitch lift** (1.08×) — subtly raises the fundamental frequency
- **Pre-emphasis** (0.085) — boosts high-frequency crispness
- **Three-tap reverb** at 8.0 ms, 15.5 ms, and 24.0 ms with graduated gains — adds a crystalline spatial quality
- **Stereo widening** (6.8 ms) — creates a subtle stereo image

The DSP parameters are stored in `/opt/raphael-multimodal/tts/kokoro/raphael_dsp.json` and loaded at runtime.

- **Endpoint:** `POST /v1/audio/speech` (OpenAI-compatible)
- **Config reference:** `TTS_URL` in `config.py` points to `http://{ORIN_NANO_HOST}:8880/v1/audio/speech`

### Legacy TTS (Piper) — Retired

Piper with `en_US-amy-medium` was previously deployed on `thinkpad-p53` and `pi4-worker-01`. The `migrate-raphael-voice.yml` playbook explicitly **stops and disables** the legacy `raphael-tts` systemd service on both nodes. These deployments are no longer active.

### Nightly Voice Training — GPT-SoVITS

An autonomous voice optimizer runs nightly at **03:00 AM** on the Orin Nano via a systemd oneshot service (`raphael-tts-nightly-train.service`). It uses a GPT-SoVITS venv at `/opt/gpt-sovits/venv` and can restart both `gpt-sovits-backend` and `raphael-tts` services via a scoped sudoers rule.

---

## 3. How It Is Deployed & Wired Together

### Deployment Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-multimodal.yml` | `agx-orin` | Original STT + TTS + Vision deploy |
| `deploy-orin-kokoro.yml` | `agx-orin` | Kokoro-82M TTS with DSP |
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` | Current production deploy |
| `nightly-tts-train.yml` | `orin-nano` | Nightly voice optimizer |

### Key File Paths on `orin-nano` (`192.168.1.116`)

- **STT server:** `/opt/raphael-multimodal/stt/server.py`
- **TTS server:** `/opt/raphael-multimodal/tts/server.py`
- **Kokoro model:** `/opt/raphael-multimodal/tts/kokoro/kokoro-v1.0.onnx`
- **Voices bundle:** `/opt/raphael-multimodal/tts/kokoro/voices-v1.0.bin`
- **DSP config:** `/opt/raphael-multimodal/tts/kokoro/raphael_dsp.json`
- **Shared venv:** `/opt/raphael-multimodal/venv`

### Data Flow

1. **Raphael's orchestrator** calls `STT_URL` with an uploaded audio file → STT returns transcription text.
2. The LLM generates a response → orchestrator calls `TTS_URL` with the response text → TTS returns a WAV audio stream.
3. The Kokoro engine lazily initializes on first request (`get_engine()` pattern), loading the ONNX model and voices bundle into memory.
4. Raw Kokoro audio is post-processed through `apply_raphael_dsp()` which applies pitch, pre-emphasis, reverb taps, and stereo widening before returning the final WAV bytes.

### Systemd Units

- **`raphael-tts-nightly-train.service`** — oneshot, runs `autonomous_voice_optimizer.py` at 03:00 daily
- **`raphael-tts`** — the TTS sidecar service (referenced in migration and sudoers rules)
- **`gpt-sovits-backend`** — the GPT-SoVITS training backend

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 10:31 AM EST.*
