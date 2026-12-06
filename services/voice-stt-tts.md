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
- **Output:** 16-bit stereo WAV at the model's native sample rate, speed 0.96.
- **Config reference:** `TTS_URL` in `config.py` points to `http://{ORIN_NANO_HOST}:8880/v1/audio/speech`

### Nightly Voice Training — Timer at 03:00

A systemd oneshot service (`raphael-tts-nightly-train`) runs `autonomous_voice_optimizer.py` every night at 03:00 on the Orin Nano. It uses a **GPT-SoVITS** venv at `/opt/gpt-sovits/venv` and a training dataset at `/opt/raphael-tts-dataset/train_sage`. The optimizer can restart both `gpt-sovits-backend` and `raphael-tts` via a scoped sudoers rule (`/etc/sudoers.d/raphael-tts-train`).

### Legacy TTS (Retired)

Earlier deployments used **Piper** with the `en_US-amy-medium` ONNX voice on `thinkpad-p53` and `pi4-worker-01`. The `migrate-raphael-voice.yml` playbook explicitly stops and disables `raphael-tts` on both of those hosts. A fine-tuned checkpoint was exported to `raphael.onnx` and deployed to the AGX Orin's voices directory before retirement.

---

## 3. How It Is Deployed & Wired Together

### Deployment Playbooks

| Playbook | Target | What It Does |
|---|---|---|
| `deploy-orin-multimodal.yml` | AGX Orin | Creates `/opt/raphael-multimodal/` structure, venv, installs faster-whisper + piper-tts + FastAPI, writes STT server, downloads Qwen2.5-VL-7B for vision |
| `deploy-orin-kokoro.yml` | AGX Orin | Installs `kokoro-onnx` + `soundfile`, downloads Kokoro-82M ONNX model & voices bundle, writes DSP JSON, writes Kokoro TTS server, restarts `raphael-tts` |
| `migrate-tier0-to-orin-nano.yml` | Orin Nano | Full Tier-0 migration: creates directory tree, venv, installs faster-whisper + kokoro-onnx, copies pre-staged Kokoro model files, writes STT server with homelab prompt, writes DSP params |
| `deploy_raphael_tts_ubuntu.yml` | thinkpad-p53 | Legacy: installs Piper + espeak-ng, downloads `en_US-amy-medium` ONNX, deploys HTTP TTS server with CUDA ONNX Runtime |
| `deploy_raphael_tts_alpine.yml` | pi4-worker-01 | Legacy: installs Alpine-native `py3-onnxruntime`, `espeak-ng`, deploys synthesis wrapper script |
| `nightly-tts-train.yml` | Orin Nano | Deploys `autonomous_voice_optimizer.py`, configures sudoers for TTS service control, installs `raphael-tts-nightly-train.service` + timer |
| `migrate-raphael-voice.yml` | thinkpad-p53 → AGX Orin | Exports fine-tuned Piper checkpoint to ONNX, copies to AGX Orin voices dir, restarts TTS, retires legacy services |

### Data Flow

```
┌─────────────────────────────────────────────────────────────────┐
│  Raphael Core (ai-master)                                       │
│                                                                 │
│  config.py                                                      │
│    STT_URL → http://192.168.1.116:8001/v1/audio/transcriptions │
│    TTS_URL → http://192.168.1.116:8880/v1/audio/speech         │
└───────────────┬─────────────────────────────┬───────────────────┘
                │ POST audio file             │ POST {input, voice}
                ▼                             ▼
┌───────────────────────┐     ┌───────────────────────────────────┐
│  STT Sidecar (:8001)  │     │  TTS Sidecar (:8880)              │
│  faster-whisper       │     │  Kokoro-82M ONNX                  │
│  small.en int8        │     │  + Great Sage DSP chain           │
│  homelab vocab prompt │     │  pitch_lift → pre_emphasis →      │
│                       │     │  multi-tap delay → stereo widen   │
│  Returns: JSON text   │     │  Returns: 16-bit stereo WAV       │
└───────────────────────┘     └───────────────────────────────────┘
```

### Key File Paths on Orin Nano

| Path | Contents |
|---|---|
| `/opt/raphael-multimodal/venv/` | Shared Python venv (faster-whisper, kokoro-onnx, FastAPI, uvicorn, numpy, soundfile) |
| `/opt/raphael-multimodal/stt/server.py` | STT FastAPI app |
| `/opt/raphael-multimodal/tts/server.py` | Kokoro TTS FastAPI app |
| `/opt/raphael-multimodal/tts/kokoro/kokoro-v1.0.onnx` | Kokoro-82M model weights |
| `/opt/raphael-multimodal/tts/kokoro/voices-v1.0.bin` | Kokoro voice embeddings bundle |
| `/opt/raphael-multimodal/tts/kokoro/raphael_dsp.json` | DSP parameter file |
| `/opt/raphael-tts-dataset/train_sage/` | Nightly training dataset & optimizer script |

### Systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `raphael-tts` | simple (long-running) | Boot / manual restart |
| `raphael-tts-nightly-train.service` | oneshot | Timer at 03:00 daily |
| `raphael-tts-nightly-train.timer` | timer | Persistent, enabled |

The nightly optimizer runs with `LD_LIBRARY_PATH` pointing to CUDA 12.6 libraries on aarch64 and the GPT-SoVITS venv's NVIDIA packages (cudss, cusparselt). It has passwordless sudo scoped to only start/stop/restart `gpt-sovits-backend` and `raphael-tts`.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 20:26 UTC.*
