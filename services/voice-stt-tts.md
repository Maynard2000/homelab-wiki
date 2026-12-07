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

1. Incoming text is passed to `kokoro.create()` with voice `af_aoede`, speed 0.96, language `en-us`.
2. Raw mono samples are fed through `apply_raphael_dsp()`, which applies pitch resampling, pre-emphasis filtering, multi-tap delay, and stereo widening.
3. The result is packaged as a 2-channel, 16-bit WAV and returned as `audio/wav`.

- **Endpoint:** `POST /v1/audio/speech` (OpenAI-compatible)
- **Config reference:** `TTS_URL` in `config.py` points to `http://{ORIN_NANO_HOST}:8880/v1/audio/speech`

### Voice Alias Routing

The TTS server normalizes voice names: any request for `"great_sage"`, `"raphael"`, `"amy"`, or `"af_aoede"` is mapped to the Kokoro voice `af_aoede`. This means the rest of the stack can use whatever name feels natural without needing to know the underlying model voice ID.

### Nightly Voice Training — `raphael-tts-nightly-train`

A systemd timer fires at **03:00 daily** on the Orin Nano, running `autonomous_voice_optimizer.py` from `/opt/raphael-tts-dataset/train_sage/`. This script uses the GPT-SoVITS framework to autonomously fine-tune the voice model. It has passwordless sudo access to restart both `gpt-sovits-backend` and `raphael-tts` services via a scoped sudoers rule at `/etc/sudoers.d/raphael-tts-train`.

The training pipeline includes an **ECAPA-TDNN speaker verification** step (via SpeechBrain) that uses faster-whisper to filter training samples, ensuring only speech matching the target voice profile is used for fine-tuning.

### GPT-SoVITS Sidecar Adapter

A separate FastAPI adapter (`tts_adapter_server.py`) manages GPT-SoVITS voice profiles. It loads a JSON profile from disk at startup, merging over defaults, and tracks which GPT and SoVITS weight files are currently loaded. This allows the nightly training cycle to swap in newly trained weights without manual intervention.

---

## 3. How It Is Deployed & Wired Together

### Deployment Playbooks

| Playbook | Target Host | Purpose |
|---|---|---|
| `deploy-orin-multimodal.yml` | AGX Orin | Original STT + TTS + Vision sidecar deployment |
| `deploy-orin-kokoro.yml` | AGX Orin | Kokoro-82M TTS with fitted DSP (upgrade) |
| `migrate-tier0-to-orin-nano.yml` | Orin Nano | Full Tier-0 migration: STT, Kokoro TTS, RAG |
| `deploy_raphael_tts_ubuntu.yml` | thinkpad-p53 | Legacy Piper TTS on Ubuntu |
| `deploy_raphael_tts_alpine.yml` | pi4-worker-01 | Legacy Piper TTS on Alpine |
| `migrate-raphael-voice.yml` | thinkpad-p53 → AGX Orin | Export fine-tuned ONNX, deploy, retire legacy |
| `nightly-tts-train.yml` | Orin Nano | GPT-SoVITS autonomous optimizer + timer |

### Directory Layout (Orin Nano)

```
/opt/raphael-multimodal/
├── venv/                          # Shared Python venv
├── stt/
│   └── server.py                  # faster-whisper STT (port 8001)
├── tts/
│   ├── server.py                  # Kokoro-82M TTS (port 8880)
│   ├── kokoro/
│   │   ├── kokoro-v1.0.onnx       # Model weights (~300MB)
│   │   ├── voices-v1.0.bin        # Voice embeddings bundle
│   │   └── raphael_dsp.json       # Fitted DSP parameters
│   └── voices/                    # Fine-tuned voice exports (legacy)
```

### Data Flow

```
┌──────────────┐   audio/wav    ┌─────────────────┐   transcript text
│  Caller      │ ──────────────▶│  STT :8001      │ ──────────────────▶  LLM
│  (Raphael    │                │  faster-whisper  │
│   core)      │                └─────────────────┘
│              │   text input   ┌─────────────────┐   audio/wav
│              │ ──────────────▶│  TTS :8880      │ ──────────────────▶  Speaker
│              │                │  Kokoro + DSP   │
└──────────────┘                └─────────────────┘
```

1. **Inbound audio** arrives at STT port 8001 as a multipart file upload. faster-whisper transcribes it and returns plain text.
2. **Outbound text** arrives at TTS port 8880 as a JSON body. Kokoro synthesizes mono samples, the DSP chain shapes them, and a stereo WAV is returned.
3. Both URLs are configured in `config.py` via environment variables (`STT_URL`, `TTS_URL`), defaulting to the Orin Nano's IP.

### Service Dependencies & Startup

- The `raphael-tts` systemd unit runs both STT and TTS servers (shared unit).
- The nightly training timer (`raphael-tts-nightly-train.timer`) is enabled and started by `nightly-tts-train.yml`.
- After any model or code change, the playbook restarts `raphael-tts` via `ansible.builtin.systemd` and verifies health at `http://localhost:8880/health`.

### Legacy Retirement

The `migrate-raphael-voice.yml` playbook explicitly **stops and disables** the legacy `raphael-tts` service on both `thinkpad-p53` and `pi4-worker-01`, ensuring all voice traffic flows through the Orin Nano's Kokoro pipeline. The legacy Piper models remain on disk but are no longer served.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 08:49 AM EST.*
