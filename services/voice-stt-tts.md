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

The DSP parameters are stored in `/opt/raphael-multimodal/tts/kokoro/raphael_dsp.json` and loaded at startup. The synthesis pipeline works as follows:

1. Incoming text is passed to `kokoro.create()` with voice `af_aoede` (mapped from aliases `great_sage`, `raphael`, `amy`), speed 0.96, language `en-us`.
2. Raw mono samples are fed through `apply_raphael_dsp()`, which applies pitch resampling, pre-emphasis filtering, multi-tap delay, and stereo widening.
3. The result is packaged as a 2-channel, 16-bit WAV and returned as `audio/wav`.

- **Endpoint:** `POST /v1/audio/speech` (OpenAI-compatible)
- **Health:** `GET /health`
- **Config reference:** `TTS_URL` in `config.py` points to `http://{ORIN_NANO_HOST}:8880/v1/audio/speech`

### Legacy TTS (Piper) — Retired

Earlier deployments used **Piper** with the `en_US-amy-medium` ONNX voice model on `thinkpad-p53` and `pi4-worker-01`. These ran via `onnxruntime` with `espeak-ng` for phonemization. The `migrate-raphael-voice.yml` playbook explicitly stops and disables the legacy `raphael-tts` service on both nodes. A fine-tuned checkpoint export path (`piper.train.export_onnx`) also existed but has been superseded by Kokoro.

### Nightly Voice Training — Timer at 03:00

The `raphael-tts-nightly-train` systemd timer fires daily at 03:00 on the Orin Nano. It runs `autonomous_voice_optimizer.py` from `/opt/raphael-tts-dataset/train_sage/` using the GPT-SoVITS venv at `/opt/gpt-sovits/venv`. The service is `Type=oneshot` and has passwordless sudo access to restart both `gpt-sovits-backend` and `raphael-tts` services. The `LD_LIBRARY_PATH` is configured for CUDA 12.6 on aarch64.

---

## 3. How It Is Deployed & Wired Together

### Deployment Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-multimodal.yml` | `agx-orin` | Original STT + TTS + Vision sidecar deployment |
| `deploy-orin-kokoro.yml` | `agx-orin` | Kokoro-82M TTS with fitted DSP (replaces Piper) |
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` | Copies STT, Kokoro TTS, and RAG to Orin Nano |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper TTS server |
| `deploy_raphael_tts_alpine.yml` | `pi4-worker-01` | Legacy Alpine-native Piper TTS |
| `migrate-raphael-voice.yml` | multi-host | Export fine-tuned ONNX, deploy to AGX Orin, retire legacy |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS autonomous optimizer + timer |

### Directory Layout (Orin Nano)

```
/opt/raphael-multimodal/
├── venv/                          # Shared Python venv (faster-whisper, kokoro-onnx, FastAPI, uvicorn)
├── stt/
│   └── server.py                  # faster-whisper STT server
├── tts/
│   ├── server.py                  # Kokoro-82M TTS server
│   ├── kokoro/
│   │   ├── kokoro-v1.0.onnx       # Model weights (~300MB)
│   │   ├── voices-v1.0.bin        # Voice embeddings bundle
│   │   └── raphael_dsp.json       # Fitted DSP parameters
│   └── voices/                    # Fine-tuned voice exports (legacy)
```

### Data Flow

```
┌──────────────┐   audio/wav    ┌─────────────────┐   transcription text
│  Client /    │ ──────────────▶│  STT :8001       │ ──────────────────▶  Raphael brain
│  Mic input   │                │  faster-whisper  │
└──────────────┘                └─────────────────┘

┌──────────────┐   text JSON    ┌─────────────────┐   audio/wav (stereo)
│  Raphael     │ ──────────────▶│  TTS :8880       │ ──────────────────▶  Speaker output
│  brain       │                │  Kokoro + DSP    │
└──────────────┘                └─────────────────┘
```

### Systemd & Permissions

- The `raphael-tts` unit manages both STT and TTS processes on the Orin Nano.
- The `raphael-tts-nightly-train` timer triggers the optimizer at 03:00 daily.
- A sudoers drop-in at `/etc/sudoers.d/raphael-tts-train` grants `maynard` passwordless `systemctl start/stop/restart` for `gpt-sovits-backend` and `raphael-tts` only.
- All files under `/opt/raphael-multimodal/` are owned by `maynard:maynard`.

### Configuration Integration

From `config.py`, the rest of the stack references these services via environment variables:

```python
STT_URL = os.getenv("STT_URL", f"http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions")
TTS_URL = os.getenv("TTS_URL", f"http://{ORIN_NANO_HOST}:8880/v1/audio/speech")
```

Both default to the Orin Nano at `192.168.1.116`. Any component that needs to transcribe audio or synthesize speech simply calls these URLs using standard HTTP—no special SDK required.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 10:56 AM EST.*
