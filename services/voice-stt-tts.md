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

The DSP parameters are stored in `/opt/raphael-multimodal/tts/kokoro/raphael_dsp.json` and loaded at runtime by the server. The voice name `af_aoede` is used as the default for any request matching `great_sage`, `raphael`, `amy`, or `af_aoede`.

- **Endpoint:** `POST /v1/audio/speech` (returns `audio/wav`)
- **Health:** `GET /health`
- **Config reference:** `TTS_URL` in `config.py` points to `http://{ORIN_NANO_HOST}:8880/v1/audio/speech`

### Nightly Voice Training — Timer at 03:00

A systemd oneshot service (`raphael-tts-nightly-train`) runs `autonomous_voice_optimizer.py` every night at 03:00 on the Orin Nano. It uses a **GPT-SoVITS** venv at `/opt/gpt-sovits/venv` and a training dataset directory at `/opt/raphael-tts-dataset/train_sage`. The optimizer can restart both `gpt-sovits-backend` and `raphael-tts` via a scoped sudoers rule (`/etc/sudoers.d/raphael-tts-train`).

### Legacy TTS (Retired)

Earlier deployments used **Piper** with the `en_US-amy-medium` ONNX voice model on `thinkpad-p53` and `pi4-worker-01`. The `migrate-raphael-voice.yml` playbook explicitly stops and disables `raphael-tts` on both hosts, then deploys the fine-tuned voice to the AGX Orin. These are now inactive.

---

## 3. How It Is Deployed & Wired Together

### Deployment Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-multimodal.yml` | `agx-orin` | Original STT + TTS + Vision sidecar deployment |
| `deploy-orin-kokoro.yml` | `agx-orin` | Kokoro-82M TTS with fitted DSP |
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` | Copies STT, Kokoro TTS, and RAG to Orin Nano |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper TTS server (retired) |
| `deploy_raphael_tts_alpine.yml` | `pi4-worker-01` | Legacy Alpine Piper TTS (retired) |
| `migrate-raphael-voice.yml` | `thinkpad-p53` → `agx-orin` → `pi4-worker-01` | Export fine-tuned ONNX, deploy, retire legacy |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS autonomous optimizer + timer |

### Data Flow

```
┌─────────────────────────────────────────────────────────────────┐
│  Raphael Core (ai-master)                                       │
│  config.py reads:                                               │
│    STT_URL = http://192.168.1.116:8001/v1/audio/transcriptions │
│    TTS_URL = http://192.168.1.116:8880/v1/audio/speech         │
└───────────────┬─────────────────────────────┬───────────────────┘
                │ POST audio file             │ POST {input, voice}
                ▼                             ▼
┌───────────────────────┐       ┌─────────────────────────────────┐
│  STT Sidecar (:8001)  │       │  TTS Sidecar (:8880)            │
│  faster-whisper       │       │  Kokoro-82M ONNX                │
│  small.en, int8       │       │  + Great Sage DSP chain         │
│  Returns: transcript  │       │  Returns: stereo WAV bytes      │
└───────────────────────┘       └─────────────────────────────────┘
```

### TTS Server Internals

The Kokoro server (`/opt/raphael-multimodal/tts/server.py`) lazily loads the model via `get_engine()`, which instantiates `Kokoro(MODEL_PATH, VOICES_PATH)` on first request. Each synthesis request:

1. Maps the requested voice name to `af_aoede` if it matches known aliases.
2. Calls `kokoro.create(req.input, voice=voice_name, speed=0.96, lang="en-us")` to generate mono float32 samples.
3. Passes samples through `apply_raphael_dsp()` which applies pitch resampling, pre-emphasis filtering, multi-tap delay, and Haas stereo widening.
4. Writes the result as a 2-channel, 16-bit PCM WAV into a `BytesIO` buffer and returns it as `audio/wav`.

### STT Server Internals

The STT server (`/opt/raphael-multimodal/stt/server.py`) loads `WhisperModel("small.en", device="auto", compute_type="int8")` at import time. On each request it saves the uploaded file to a temp directory, runs transcription with the homelab vocabulary prompt, and returns the text.

### Nightly Training Wiring

The `nightly-tts-train.yml` playbook installs:
- The optimizer script at `/opt/raphael-tts-dataset/train_sage/autonomous_voice_optimizer.py`
- A sudoers fragment allowing `maynard` to start/stop/restart `gpt-sovits-backend` and `raphael-tts` without password
- A systemd oneshot unit with CUDA library paths configured for the Jetson's aarch64 environment
- A timer (`raphael-tts-nightly-train.timer`) enabled at 03:00 daily

### Key File Paths

| Path | Contents |
|---|---|
| `/opt/raphael-multimodal/venv/` | Shared Python venv (faster-whisper, kokoro-onnx, FastAPI, uvicorn, numpy, soundfile) |
| `/opt/raphael-multimodal/stt/server.py` | STT FastAPI app |
| `/opt/raphael-multimodal/tts/server.py` | Kokoro TTS FastAPI app |
| `/opt/raphael-multimodal/tts/kokoro/kokoro-v1.0.onnx` | Kokoro model weights |
| `/opt/raphael-multimodal/tts/kokoro/voices-v1.0.bin` | Kokoro voice embeddings |
| `/opt/raphael-multimodal/tts/kokoro/raphael_dsp.json` | DSP parameter file |
| `/opt/raphael-tts-dataset/train_sage/` | Nightly training data & optimizer |
| `/opt/gpt-sovits/venv/` | GPT-SoVITS training environment |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 12:37 UTC.*
