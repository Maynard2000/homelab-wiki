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

A systemd oneshot service (`raphael-tts-nightly-train`) runs `autonomous_voice_optimizer.py` every night at 03:00. It uses **GPT-SoVITS** to fine-tune the voice model. The service has passwordless sudo access to restart `gpt-sovits-backend` and `raphael-tts` only (scoped via `/etc/sudoers.d/raphael-tts-train`). Training data lives at `/opt/raphael-tts-dataset/train_sage`, and the GPT-SoVITS venv is at `/opt/gpt-sovits/venv`.

### Legacy TTS (Retired)

Earlier deployments used **Piper** with the `en_US-amy-medium` ONNX voice on `thinkpad-p53` and `pi4-worker-01`. The `migrate-raphael-voice.yml` playbook exports fine-tuned Piper checkpoints to ONNX, deploys them to the AGX Orin, then stops and disables the legacy `raphael-tts` service on both old hosts. These are now retired in favor of Kokoro-82M.

---

## 3. How It Is Deployed & Wired Together

### Deployment Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-multimodal.yml` | AGX Orin | Original STT + TTS + Vision sidecar deploy |
| `deploy-orin-kokoro.yml` | AGX Orin | Kokoro-82M TTS with fitted DSP |
| `migrate-tier0-to-orin-nano.yml` | Orin Nano | Full Tier-0 migration (STT, Kokoro TTS, RAG) |
| `deploy_raphael_tts_ubuntu.yml` | thinkpad-p53 | Legacy Piper TTS server |
| `deploy_raphael_tts_alpine.yml` | pi4-worker-01 | Legacy Alpine Piper TTS |
| `migrate-raphael-voice.yml` | thinkpad-p53 → AGX Orin | Export fine-tuned voice, retire legacy |
| `nightly-tts-train.yml` | Orin Nano | GPT-SoVITS nightly training timer |

### Directory Layout on Orin Nano

```
/opt/raphael-multimodal/
├── venv/                          # Shared Python venv
├── stt/
│   └── server.py                  # faster-whisper STT (port 8001)
├── tts/
│   ├── server.py                  # Kokoro TTS (port 8880)
│   ├── kokoro/
│   │   ├── kokoro-v1.0.onnx       # Kokoro-82M model
│   │   ├── voices-v1.0.bin        # Voice embeddings bundle
│   │   └── raphael_dsp.json       # DSP parameters
│   └── voices/                    # Fine-tuned voice exports
/opt/raphael-tts-dataset/
└── train_sage/
    └── autonomous_voice_optimizer.py
```

### Data Flow

1. **STT path:** Audio file → `POST /v1/audio/transcriptions` on port 8001 → faster-whisper transcribes with homelab vocabulary prompt → JSON transcription returned.
2. **TTS path:** Text → `POST /v1/audio/speech` on port 8880 → Kokoro-82M synthesizes with voice `af_aoede` at speed 0.96 → `apply_raphael_dsp()` applies pitch lift, pre-emphasis, multi-tap delay, and stereo widening → stereo WAV returned.
3. **Training loop:** Timer fires at 03:00 → `autonomous_voice_optimizer.py` runs GPT-SoVITS training → restarts `raphael-tts` to pick up new weights.

### Systemd & Permissions

- The `raphael-tts` unit runs both STT and TTS servers (shared service).
- `raphael-tts-nightly-train.service` is a `Type=oneshot` unit with `LD_LIBRARY_PATH` set for CUDA 12.6 on aarch64.
- Sudoers at `/etc/sudoers.d/raphael-tts-train` grants `maynard` passwordless control over only `gpt-sovits-backend` and `raphael-tts` start/stop/restart.

### Configuration Integration

From `config.py`, the main Raphael application references both services:

```python
STT_URL = os.getenv("STT_URL", f"http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions")
TTS_URL = os.getenv("TTS_URL", f"http://{ORIN_NANO_HOST}:8880/v1/audio/speech")
```

Both use the `ORIN_NANO_HOST` environment variable (default `192.168.1.116`), making them overridable for testing or failover.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 00:21 UTC.*
