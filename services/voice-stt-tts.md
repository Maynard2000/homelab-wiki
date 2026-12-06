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

The DSP parameters are stored in `/opt/raphael-multimodal/tts/kokoro/raphael_dsp.json` and loaded at startup. The server maps voice aliases (`"great_sage"`, `"raphael"`, `"amy"`) to the Kokoro voice `af_aoede`, runs synthesis at speed 0.96, applies the DSP chain, and returns a stereo 16-bit WAV.

- **Endpoint:** `POST /v1/audio/speech` (OpenAI-compatible)
- **Health:** `GET /health`
- **Config reference:** `TTS_URL` in `config.py` points to `http://{ORIN_NANO_HOST}:8880/v1/audio/speech`

### Nightly Voice Training — Timer at 03:00

A systemd oneshot service (`raphael-tts-nightly-train`) runs `autonomous_voice_optimizer.py` daily at 03:00 on the Orin Nano. It uses the GPT-SoVITS venv at `/opt/gpt-sovits/venv` and the training dataset at `/opt/raphael-tts-dataset/train_sage`. A dedicated sudoers rule (`/etc/sudoers.d/raphael-tts-train`) grants the `maynard` user passwordless `systemctl` control over `gpt-sovits-backend` and `raphael-tts` only—nothing else.

### Legacy TTS (Retired)

Earlier deployments used **Piper** with the `en_US-amy-medium` ONNX voice model on `thinkpad-p53` and `pi4-worker-01`. The `migrate-raphael-voice.yml` playbook explicitly stops and disables `raphael-tts` on both hosts. A fine-tuned checkpoint was exported to `raphael.onnx` and copied to the AGX Orin's voices directory before retirement.

---

## 3. How It Is Deployed & Wired Together

### Deployment Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-multimodal.yml` | AGX Orin | Original STT + TTS + Vision sidecar bundle |
| `deploy-orin-kokoro.yml` | AGX Orin | Kokoro-82M TTS with fitted DSP |
| `migrate-tier0-to-orin-nano.yml` | Orin Nano | Copies STT, Kokoro TTS, and RAG to Orin Nano |
| `deploy_raphael_tts_ubuntu.yml` | thinkpad-p53 | Legacy Piper TTS server (retired) |
| `deploy_raphael_tts_alpine.yml` | pi4-worker-01 | Legacy native Alpine Piper TTS (retired) |
| `migrate-raphael-voice.yml` | thinkpad-p53 → AGX Orin | Export fine-tuned voice, retire legacy |
| `nightly-tts-train.yml` | Orin Nano | Deploy autonomous voice optimizer + timer |

### Directory Layout on Orin Nano

```
/opt/raphael-multimodal/
├── venv/                          # Shared Python venv (faster-whisper, kokoro-onnx, FastAPI, uvicorn)
├── stt/
│   └── server.py                  # faster-whisper STT sidecar
├── tts/
│   ├── server.py                  # Kokoro-82M TTS sidecar
│   ├── kokoro/
│   │   ├── kokoro-v1.0.onnx       # Model weights (~300 MB)
│   │   ├── voices-v1.0.bin        # Voice embeddings bundle
│   │   └── raphael_dsp.json       # Fitted DSP parameters
│   └── voices/                    # Fine-tuned voice exports (raphael.onnx)
```

### Data Flow

```
┌──────────────┐   audio/wav    ┌──────────────────┐   transcript text
│  Client /    │ ──────────────▶│  STT :8001       │ ──────────────────▶  LLM / Raphael brain
│  Home Assistant│              │  faster-whisper  │
└──────────────┘               └──────────────────┘

┌──────────────┐   JSON text    ┌──────────────────┐   audio/wav (stereo)
│  LLM /       │ ──────────────▶│  TTS :8880       │ ──────────────────▶  Speaker / HA
│  Raphael     │               │  Kokoro + DSP    │
└──────────────┘               └──────────────────┘
```

1. **Inbound audio** hits `POST /v1/audio/transcriptions` on port 8001. The file is saved to a temp file, passed through faster-whisper with the homelab vocabulary prompt, and the transcription is returned as JSON.
2. **Outbound speech** hits `POST /v1/audio/speech` on port 8880. The server lazily loads the Kokoro model on first request (`get_engine()`), synthesizes audio at speed 0.96 using voice `af_aoede`, applies the DSP chain (pitch lift → pre-emphasis → multi-tap delay → stereo widening), writes a stereo 16-bit WAV into a `BytesIO` buffer, and returns it as `audio/wav`.

### Systemd & Timer Units

- **`raphael-tts`** — The main service running both STT and TTS FastAPI apps via uvicorn on the Orin Nano.
- **`raphael-tts-nightly-train.service`** — A `Type=oneshot` unit that executes `autonomous_voice_optimizer.py` with CUDA library paths set via `LD_LIBRARY_PATH`. Paired with a `.timer` enabled at 03:00 daily.

### Environment Configuration

All URLs are resolved in `config.py` from environment variables with sensible defaults:

```python
STT_URL = os.getenv("STT_URL", f"http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions")
TTS_URL = os.getenv("TTS_URL", f"http://{ORIN_NANO_HOST}:8880/v1/audio/speech")
```

This means any service in the stack that imports `config.py` can call STT or TTS without hardcoding IPs—just set `ORIN_NANO_HOST` in `.env` and both endpoints resolve automatically.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 16:23 UTC.*
