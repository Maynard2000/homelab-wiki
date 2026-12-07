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
- **Voice selection:** Requests for `"great_sage"`, `"raphael"`, `"amy"`, or `"af_aoede"` all resolve to the `af_aoede` Kokoro voice.
- **Output:** 16-bit stereo WAV at the model's native sample rate, generated at `speed=0.96`.
- **Config reference:** `TTS_URL` in `config.py` points to `http://{ORIN_NANO_HOST}:8880/v1/audio/speech`

### Legacy TTS (Retired)

Earlier iterations used **Piper** with the `en_US-amy-medium` ONNX voice on the thinkpad-p53 and pi4-worker-01. The `migrate-raphael-voice.yml` playbook explicitly stops and disables `raphael-tts` on both hosts. A fine-tuned checkpoint was exported to `raphael.onnx` and deployed to the AGX Orin's `/opt/raphael-multimodal/tts/voices/` directory before the Kokoro migration superseded it.

### Nightly Voice Training — 03:00 Timer

The `raphael-tts-nightly-train` systemd timer fires daily at 03:00 on the Orin Nano. It runs `autonomous_voice_optimizer.py` from `/opt/raphael-tts-dataset/train_sage/` using the GPT-SoVITS venv at `/opt/gpt-sovits/venv`. A dedicated sudoers rule (`/etc/sudoers.d/raphael-tts-train`) grants the `maynard` user passwordless `systemctl` control over only `gpt-sovits-backend` and `raphael-tts` — nothing else — so the optimizer can restart services after training without full root access.

---

## 3. How It Is Deployed & Wired Together

### Deployment Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-multimodal.yml` | agx-orin | Original STT + TTS + vision sidecar deployment |
| `deploy-orin-kokoro.yml` | agx-orin | Kokoro-82M TTS with fitted DSP |
| `migrate-tier0-to-orin-nano.yml` | orin-nano | Copies STT, Kokoro TTS, and RAG to Orin Nano (current production) |
| `deploy_raphael_tts_ubuntu.yml` | thinkpad-p53 | Legacy Piper TTS server |
| `deploy_raphael_tts_alpine.yml` | pi4-worker-01 | Legacy Alpine-native Piper TTS |
| `migrate-raphael-voice.yml` | thinkpad-p53 → agx-orin | Exports fine-tuned ONNX, deploys, retires legacy |
| `nightly-tts-train.yml` | orin-nano | Installs autonomous voice optimizer + 03:00 timer |

### Directory Layout (Orin Nano — Production)

```
/opt/raphael-multimodal/
├── venv/                          # Shared Python venv (faster-whisper, kokoro-onnx, fastapi, uvicorn, numpy, soundfile, onnxruntime)
├── stt/
│   └── server.py                  # faster-whisper STT FastAPI app
├── tts/
│   ├── server.py                  # Kokoro-82M TTS FastAPI app
│   ├── kokoro/
│   │   ├── kokoro-v1.0.onnx       # Kokoro model weights
│   │   ├── voices-v1.0.bin        # Kokoro voice embeddings
│   │   └── raphael_dsp.json       # Fitted DSP parameters
│   └── voices/
│       ├── raphael.onnx           # Legacy fine-tuned Piper voice (retained)
│       └── raphael.onnx.json
```

### Data Flow

1. **STT path:** Audio file → `POST /v1/audio/transcriptions` on port **8001** → faster-whisper transcribes with homelab vocabulary prompt → JSON transcription returned.
2. **TTS path:** Text string → `POST /v1/audio/speech` on port **8880** → Kokoro-82M generates mono samples at `speed=0.96` using voice `af_aoede` → `apply_raphael_dsp()` applies pitch lift, pre-emphasis, multi-tap delay, and Haas stereo widening → 16-bit stereo WAV returned.
3. **Config wiring:** `config.py` reads `ORIN_NANO_HOST` (default `192.168.1.116`) and constructs both `STT_URL` and `TTS_URL` from it, so any caller in the stack (Raphael's main agent, voice assistants, etc.) uses the same environment-driven addresses.

### Systemd & Permissions

- The `raphael-tts` unit manages the TTS server process; the STT server runs alongside it under the same service umbrella.
- The `raphael-tts-nightly-train.service` is a `Type=oneshot` unit triggered by its companion `.timer` at 03:00 daily. It sets `LD_LIBRARY_PATH` to include CUDA 12.6 and NVIDIA cuDSS/cusparselt libraries from the GPT-SoVITS venv.
- All files under `/opt/raphael-multimodal/` are owned by `maynard:maynard` with `0755` directories and `0644` files.
- The sudoers drop-in at `/etc/sudoers.d/raphael-tts-train` (mode `0440`) restricts passwordless systemctl to exactly two units: `gpt-sovits-backend` and `raphael-tts`.

### Verification

The `scripts/verify_voice_stack.sh` script (recently updated in Git) provides a quick health-check across both endpoints, confirming the STT and TTS services respond on their respective ports before the stack is considered operational.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 08:21 AM EST.*
