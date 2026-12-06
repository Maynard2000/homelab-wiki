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
| `mse_loss` | 0.20101 | Fitting quality metric (lower = better) |

The DSP converts mono output to **stereo PCM WAV** (2-channel, 16-bit) for a richer, spatial audio feel. Voice selection maps several aliases (`great_sage`, `raphael`, `amy`, `af_aoede`) to the Kokoro voice `af_aoede`.

- **Endpoint:** `POST /v1/audio/speech` (OpenAI-compatible)
- **Config reference:** `TTS_URL` in `config.py` → `http://{ORIN_NANO_HOST}:8880/v1/audio/speech`

### Nightly Voice Optimizer — 03:00 AM Timer

A systemd oneshot service (`raphael-tts-nightly-train`) runs `autonomous_voice_optimizer.py` on the Orin Nano. It can start/stop the GPT-SoVITS backend and restart the TTS service via passwordless sudo (scoped in `/etc/sudoers.d/raphael-tts-train`). This allows the voice model to improve autonomously overnight.

### Legacy TTS (Retired)

Earlier deployments used **Piper** with the `en_US-amy-medium` voice on the ThinkPad P53 and Pi 4 worker nodes. The `migrate-raphael-voice.yml` playbook exports fine-tuned Piper checkpoints to ONNX, deploys them to the AGX Orin, then **stops and disables** the legacy `raphael-tts` service on both `thinkpad-p53` and `pi4-worker-01`.

---

## 3. How It's Deployed & Wired Together

### Deployment Flow

```
Ansible Playbook                    Target
─────────────────                   ──────
migrate-tier0-to-orin-nano.yml  →   Orin Nano (STT + TTS + RAG)
deploy-orin-kokoro.yml          →   AGX Orin (Kokoro TTS)
deploy-orin-multimodal.yml      →   AGX Orin (STT + TTS + Vision)
deploy_raphael_tts_alpine.yml   →   Alpine workers (legacy)
deploy_raphael_tts_ubuntu.yml   →   Ubuntu workers (legacy)
migrate-raphael-voice.yml       →   Export fine-tuned voice, retire legacy
nightly-tts-train.yml           →   Orin Nano (training timer)
```

### Key Deployment Steps (Orin Nano — current primary)

1. **System packages:** `ffmpeg`, `libsndfile1`, `python3-venv` installed via apt.
2. **Python venv:** Created at `/opt/raphael-multimodal/venv` with `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `fastapi`, `uvicorn`, `soundfile`, `numpy`.
3. **Model files:** Kokoro-82M ONNX model (`kokoro-v1.0.onnx`) and voices bundle (`voices-v1.0.bin`) copied from staging at `/tmp/kokoro-stage/`.
4. **DSP config:** `raphael_dsp.json` written to `/opt/raphael-multimodal/tts/kokoro/`.
5. **Server scripts:** FastAPI apps written to `/opt/raphael-multimodal/stt/server.py` and `/opt/raphael-multimodal/tts/server.py`.
6. **Service restart:** `systemctl restart raphael-tts` via Ansible.

### Data Flow

```
┌──────────────┐   audio file    ┌──────────────────┐
│  Client /    │ ──────────────► │  STT :8001       │
│  Router      │                 │  faster-whisper   │
└──────────────┘                 │  small.en int8    │
                                 └────────┬─────────┘
                                          │ transcript text
                                          ▼
                                 ┌──────────────────┐
                                 │  LLM (Orin/      │
                                 │  Z170N)          │
                                 └────────┬─────────┘
                                          │ response text
                                          ▼
┌──────────────┐   WAV audio     ┌──────────────────┐
│  Speaker /   │ ◄────────────── │  TTS :8880       │
│  Client      │                 │  Kokoro-82M + DSP │
└──────────────┘                 └──────────────────┘
```

### Port Map Summary

| Port | Service | Protocol |
|---|---|---|
| 8001 | STT (faster-whisper) | HTTP / OpenAI-compatible |
| 8880 | TTS (Kokoro-82M) | HTTP / OpenAI-compatible |
| 8002 | RAG (Qdrant + FastEmbed) | HTTP |
| 8080 | LLM (llama-server) | HTTP / OpenAI-compatible |

All URLs are centralized in `config.py` via environment variables (`STT_URL`, `TTS_URL`), defaulting to the Orin Nano host. The entire pipeline is orchestrated through Ansible playbooks with idempotent model downloads, systemd service management, and health-check verification after deployment.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 08:44 UTC.*
