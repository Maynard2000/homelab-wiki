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

The DSP parameters are stored in `/opt/raphael-multimodal/tts/kokoro/raphael_dsp.json` and loaded at startup. The server maps voice aliases (`"great_sage"`, `"raphael"`, `"amy"`) to the Kokoro voice `af_aoede`, generates audio at speed 0.96, applies the DSP chain, and returns a stereo 16-bit WAV file.

- **Endpoint:** `POST /v1/audio/speech` (OpenAI-compatible)
- **Config reference:** `TTS_URL` in `config.py` points to `http://{ORIN_NANO_HOST}:8880/v1/audio/speech`

### Nightly Voice Training — Timer at 03:00

A systemd timer (`raphael-tts-nightly-train.timer`) fires daily at 03:00 AM on the Orin Nano. It runs `autonomous_voice_optimizer.py`, which uses **GPT-SoVITS** to fine-tune the voice model. The training pipeline includes an **ECAPA-TDNN speaker filter** (via SpeechBrain) and **faster-whisper** for quality validation. A sudoers rule at `/etc/sudoers.d/raphael-tts-train` grants the `maynard` user passwordless control over `gpt-sovits-backend` and `raphael-tts` services only.

### Legacy TTS (Retired)

Earlier deployments used **Piper** with the `en_US-amy-medium` ONNX voice model on `thinkpad-p53` and `pi4-worker-01`. These have been stopped and disabled via the `migrate-raphael-voice.yml` playbook, which exported fine-tuned checkpoints to ONNX, deployed them to the AGX Orin, and retired the legacy services.

---

## 3. How It Is Deployed & Wired Together

### Deployment Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-multimodal.yml` | AGX Orin | Original STT + TTS + Vision sidecar deployment |
| `deploy-orin-kokoro.yml` | AGX Orin | Kokoro-82M TTS with fitted DSP |
| `migrate-tier0-to-orin-nano.yml` | Orin Nano | Current production: STT, Kokoro TTS, RAG |
| `nightly-tts-train.yml` | Orin Nano | GPT-SoVITS nightly training timer |
| `migrate-raphael-voice.yml` | thinkpad-p53 → AGX Orin | Export fine-tuned voice, retire legacy |
| `deploy_raphael_tts_ubuntu.yml` | thinkpad-p53 | Legacy Piper TTS (retired) |
| `deploy_raphael_tts_alpine.yml` | pi4-worker-01 | Legacy Alpine Piper TTS (retired) |

### Directory Layout (Orin Nano)

```
/opt/raphael-multimodal/
├── venv/                          # Shared Python venv
├── stt/
│   └── server.py                  # faster-whisper STT (port 8001)
├── tts/
│   ├── server.py                  # Kokoro TTS (port 8880)
│   ├── kokoro/
│   │   ├── kokoro-v1.0.onnx       # Model weights
│   │   ├── voices-v1.0.bin        # Voice embeddings
│   │   └── raphael_dsp.json       # DSP parameters
│   └── voices/                    # Fine-tuned voice exports
```

### Data Flow

1. **STT path:** Audio file → `POST :8001/v1/audio/transcriptions` → faster-whisper transcribes → JSON response with text.
2. **TTS path:** Text input → `POST :8880/v1/audio/speech` → Kokoro generates mono samples → `apply_raphael_dsp()` applies pitch lift, pre-emphasis, multi-tap delay, and stereo widening → stereo WAV returned.
3. **Training path:** Timer fires at 03:00 → `autonomous_voice_optimizer.py` runs GPT-SoVITS training → ECAPA-TDNN filters speaker quality → restarts `raphael-tts` service to load updated weights.

### Key Dependencies

- **System packages:** `ffmpeg`, `libsndfile1`, `python3-venv`
- **Python packages:** `fastapi`, `uvicorn`, `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, `numpy`
- **Model files:** Kokoro-82M ONNX (~300MB) downloaded from GitHub releases; Whisper `small.en` auto-downloaded by faster-whisper on first run.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 01:35 PM EST.*
