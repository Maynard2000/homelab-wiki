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

The DSP parameters are stored in `/opt/raphael-multimodal/tts/kokoro/raphael_dsp.json` and loaded at runtime by the server.

- **Endpoint:** `POST /v1/audio/speech` (OpenAI-compatible)
- **Voice mapping:** Requests for `"great_sage"`, `"raphael"`, `"amy"`, or `"af_aoede"` all resolve to the `af_aoede` Kokoro voice profile.
- **Output:** Stereo 16-bit PCM WAV at the model's native sample rate, speed 0.96.
- **Config reference:** `TTS_URL` in `config.py` points to `http://{ORIN_NANO_HOST}:8880/v1/audio/speech`

### Nightly Voice Training — Timer at 03:00

A systemd oneshot service (`raphael-tts-nightly-train`) runs `autonomous_voice_optimizer.py` from `/opt/raphael-tts-dataset/train_sage/` using the GPT-SoVITS venv at `/opt/gpt-sovits/venv`. It uses **ECAPA-TDNN** speaker embeddings (via SpeechBrain) and faster-whisper to filter training data for voice quality. A sudoers rule at `/etc/sudoers.d/raphael-tts-train` grants `maynard` passwordless control over `gpt-sovits-backend` and `raphael-tts` services only.

---

## 3. How It Is Deployed & Wired Together

### Deployment Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-multimodal.yml` | agx-orin | Original STT + TTS (Piper) + Vision sidecar deployment |
| `deploy-orin-kokoro.yml` | agx-orin | Kokoro-82M TTS with fitted DSP (replaces Piper) |
| `migrate-tier0-to-orin-nano.yml` | orin-nano | Full Tier-0 migration: STT, Kokoro TTS, RAG to Orin Nano |
| `deploy_raphael_tts_ubuntu.yml` | thinkpad-p53 | Legacy Piper TTS HTTP server on Ubuntu |
| `deploy_raphael_tts_alpine.yml` | pi4-worker-01 | Legacy native ONNX Piper TTS on Alpine |
| `migrate-raphael-voice.yml` | thinkpad-p53 → agx-orin | Export fine-tuned checkpoint, deploy to AGX, retire legacy |
| `nightly-tts-train.yml` | orin-nano | GPT-SoVITS autonomous optimizer + timer |

### Data Flow

```
┌─────────────────────────────────────────────────────────────────┐
│  Raphael Core (ai-master)                                       │
│  config.py reads STT_URL / TTS_URL from .env                   │
└────────┬────────────────────────────────┬───────────────────────┘
         │ POST /v1/audio/transcriptions │ POST /v1/audio/speech
         ▼                              ▼
┌────────────────┐            ┌────────────────────────┐
│  STT :8001     │            │  TTS :8880             │
│  faster-whisper│            │  Kokoro-82M ONNX       │
│  small.en int8 │            │  + Great Sage DSP      │
│  Orin Nano     │            │  Orin Nano             │
└────────────────┘            └────────────────────────┘
                                         ▲
                                         │ restart after training
                               ┌─────────┴──────────┐
                               │ raphael-tts-       │
                               │ nightly-train      │
                               │ (timer 03:00)      │
                               └────────────────────┘
```

### Under the Hood

1. **System packages** installed via apt: `python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, `curl`.
2. **Python venv** at `/opt/raphael-multimodal/venv` contains: `fastapi`, `uvicorn[standard]`, `python-multipart`, `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, `numpy`.
3. **Model files** (`kokoro-v1.0.onnx`, `voices-v1.0.bin`) are staged from ai-master at `/tmp/kokoro-stage/` and copied to `/opt/raphael-multimodal/tts/kokoro/` owned by `maynard`.
4. **Server code** is written by Ansible `copy` tasks directly to `/opt/raphael-multimodal/tts/server.py` and `/opt/raphael-multimodal/stt/server.py`.
5. **Service restart** is handled by `ansible.builtin.systemd` targeting `raphael-tts` after any code or model change.
6. **TTS synthesis pipeline** in code: `kokoro.create(text, voice="af_aoede", speed=0.96, lang="en-us")` → `apply_raphael_dsp(samples, sr)` → stereo WAV bytes returned as `audio/wav`.
7. **DSP application** uses numpy interpolation for pitch lift, first-order difference for pre-emphasis, multi-tap delay with per-tap gain, and Haas stereo offset — all vectorized for speed on ARM.
8. **Legacy retirement:** `migrate-raphael-voice.yml` stops and disables `raphael-tts` on both `thinkpad-p53` and `pi4-worker-01`, ensuring no stale services compete for the voice role.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 02:16 AM EST.*
