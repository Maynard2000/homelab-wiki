# Service Deep-Dive: Speech-to-Text (STT) & Text-to-Speech (TTS)

## Overview

The homelab's voice pipeline gives Raphael the ability to **hear** (STT) and **speak** (TTS). Both capabilities run as FastAPI sidecar services on the Orin Nano (`192.168.1.116`), with historical deployments also on the AGX Orin (`192.168.1.128`). The services expose OpenAI-compatible endpoints so the rest of the stack can call them with standard client libraries.

---

## 1. What Is Installed & Configured

| Component | Engine | Host | Port | systemd Unit |
|---|---|---|---|---|
| **STT** | faster-whisper (`small.en`, int8) | Orin Nano | **8001** | `raphael-tts` (shared) |
| **TTS (primary)** | Kokoro-82M ONNX + fitted DSP | Orin Nano | **8880** | `raphael-tts` |
| **TTS (legacy)** | Piper `en_US-amy-medium` ONNX | thinkpad-p53 / pi4-worker-01 | varies | `raphael-tts` (retired) |
| **Voice training** | GPT-SoVITS autonomous optimizer | Orin Nano | — | `raphael-tts-nightly-train` (timer, 03:00) |

All services live under `/opt/raphael-multimodal/` with a shared Python venv at `/opt/raphael-multimodal/venv`.

---

## 2. What Each Service Does in Plain English

### Speech-to-Text (STT) — Port 8001

The STT sidecar accepts an audio file upload and returns a transcription. It uses **faster-whisper** running the `small.en` model at int8 precision, which balances accuracy and speed on Jetson hardware. A **homelab vocabulary prompt** is baked in so domain-specific terms (SeaweedFS, Proxmox, Tailscale, etc.) are recognized correctly rather than misheard.

- **Endpoint:** `POST /v1/audio/transcriptions` (OpenAI-compatible)
- **Health:** `GET /health` → `{"status": "ok", "node": "orin-nano", "model": "small.en"}`
- **Config reference:** `STT_URL` in `config.py` points to `http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions`

### Text-to-Speech (TTS) — Port 8880

The TTS sidecar synthesizes speech from text using **Kokoro-82M**, an ONNX-exported neural TTS model. The output is post-processed through a **mathematically fitted "Great Sage DSP"** chain that shapes the voice character:

| DSP Parameter | Value | Purpose |
|---|---|---|
| `pitch_lift` | 1.08 | Resamples audio to raise pitch slightly |
| `pre_emphasis` | 0.085 | High-frequency boost for crispness |
| `taps_ms` | [8.0, 15.5, 24.0] | Multi-tap delay times for depth |
| `gains` | [0.315, 0.2163, 0.1275] | Per-tap volume levels |
| `stereo_ms` | 6.8 | Haas-effect stereo widening offset |
| `mse_loss` | 0.20101 | Fitting quality metric |

- **Endpoint:** `POST /v1/audio/speech` (OpenAI-compatible)
- **Voice mapping:** Requests for `"great_sage"`, `"raphael"`, `"amy"`, or `"af_aoede"` all resolve to the `af_aoede` Kokoro voice.
- **Output:** 2-channel 16-bit PCM WAV at the model's native sample rate, speed 0.96.
- **Config reference:** `TTS_URL` in `config.py` points to `http://{ORIN_NANO_HOST}:8880/v1/audio/speech`

### Nightly Voice Training — 03:00 Timer

A systemd oneshot service (`raphael-tts-nightly-train`) runs `autonomous_voice_optimizer.py` every night at 03:00 on the Orin Nano. It uses the GPT-SoVITS venv at `/opt/gpt-sovits/venv` and the training dataset at `/opt/raphael-tts-dataset/train_sage`. A sudoers rule at `/etc/sudoers.d/raphael-tts-train` grants `maynard` passwordless `systemctl` control over `gpt-sovits-backend` and `raphael-tts` only — nothing else.

---

## 3. How It Is Deployed & Wired Together

### Directory Layout

```
/opt/raphael-multimodal/
├── venv/                          # Shared Python venv (faster-whisper, kokoro-onnx, FastAPI, uvicorn, numpy, soundfile)
├── stt/
│   └── server.py                  # STT FastAPI app
├── tts/
│   ├── server.py                  # Kokoro TTS FastAPI app
│   ├── kokoro/
│   │   ├── kokoro-v1.0.onnx       # Kokoro-82M model weights
│   │   ├── voices-v1.0.bin        # Kokoro voice embeddings
│   │   └── raphael_dsp.json       # Fitted DSP parameters
│   └── voices/                    # Fine-tuned Piper ONNX voices (legacy)
```

### Deployment Playbooks

| Playbook | Target | What It Does |
|---|---|---|
| `deploy-orin-multimodal.yml` | AGX Orin | Installs system deps (`ffmpeg`, `libsndfile1`), creates venv, installs `faster-whisper` + `piper-tts`, deploys STT and TTS servers |
| `deploy-orin-kokoro.yml` | AGX Orin | Installs `kokoro-onnx`, downloads Kokoro-82M model + voices from GitHub, writes DSP JSON, deploys Kokoro TTS server, restarts `raphael-tts` |
| `migrate-tier0-to-orin-nano.yml` | Orin Nano | Copies pre-staged Kokoro model files from ai-master, recreates venv with `kokoro-onnx`, deploys STT with homelab vocabulary prompt, deploys TTS with DSP |
| `deploy_raphael_tts_ubuntu.yml` | thinkpad-p53 | Legacy: installs Piper + `onnxruntime-gpu`, downloads `en_US-amy-medium`, deploys HTTP TTS server |
| `deploy_raphael_tts_alpine.yml` | pi4-worker-01 | Legacy: installs Piper via `apk`, deploys native ONNX synthesis script |
| `migrate-raphael-voice.yml` | thinkpad-p53 → AGX Orin | Exports fine-tuned Piper checkpoint to ONNX, copies to AGX Orin voices dir, restarts TTS, retires legacy services on thinkpad-p53 and pi4-worker-01 |
| `nightly-tts-train.yml` | Orin Nano | Deploys `autonomous_voice_optimizer.py`, configures sudoers, installs `raphael-tts-nightly-train` oneshot service + 03:00 timer |

### Data Flow

```
┌─────────────┐   audio file    ┌──────────────────┐   transcript text
│  Client /   │ ──────────────► │  STT :8001       │ ──────────────────►  Raphael brain
│  Raphael    │  POST /v1/      │  faster-whisper  │
│  brain      │  audio/         │  small.en int8   │
└─────────────┘  transcriptions └──────────────────┘

┌─────────────┐   text input    ┌──────────────────┐   WAV audio
│  Raphael    │ ──────────────► │  TTS :8880       │ ──────────────────►  Speaker / client
│  brain      │  POST /v1/      │  Kokoro-82M      │
│             │  audio/speech   │  + Great Sage DSP │
└─────────────┘                 └──────────────────┘
```

1. **Incoming audio** hits the STT server, which saves the upload to a temp file, runs faster-whisper with the homelab vocabulary prompt, and returns the transcription as JSON.
2. **Outgoing text** hits the TTS server, which calls `kokoro.create()` with the `af_aoede` voice at speed 0.96, applies the `apply_raphael_dsp()` chain (pitch lift → pre-emphasis → multi-tap delay → stereo widening), and returns a stereo 16-bit WAV.
3. Both servers are managed by the `raphael-tts` systemd unit. The nightly optimizer can restart the service after retraining via the scoped sudoers rule.

### Key Configuration in `config.py`

```python
STT_URL = os.getenv("STT_URL", f"http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions")
TTS_URL = os.getenv("TTS_URL", f"http://{ORIN_NANO_HOST}:8880/v1/audio/speech")
```

Both default to the Orin Nano host (`192.168.1.116`) and can be overridden via `.env`. The rest of the stack (Raphael's main brain process) calls these URLs using standard OpenAI client libraries, making the voice services a drop-in replacement for cloud APIs.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 14:25 UTC.*
