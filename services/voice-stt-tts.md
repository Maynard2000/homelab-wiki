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
- **Config reference:** `TTS_URL` in `config.py` → `http://{ORIN_NANO_HOST}:8880/v1/audio/speech`

### Nightly Voice Training — Timer at 03:00

A systemd oneshot service (`raphael-tts-nightly-train`) runs `autonomous_voice_optimizer.py` every night at 03:00 on the Orin Nano. It uses a GPT-SoVITS venv at `/opt/gpt-sovits/venv` and a training dataset at `/opt/raphael-tts-dataset/train_sage`. The optimizer can restart `gpt-sovits-backend` and `raphael-tts` via passwordless sudo (scoped in `/etc/sudoers.d/raphael-tts-train`).

### Legacy TTS (Retired)

Earlier deployments used **Piper** with the `en_US-amy-medium` ONNX voice on `thinkpad-p53` and `pi4-worker-01`. The `migrate-raphael-voice.yml` playbook explicitly stops and disables `raphael-tts` on both hosts. A fine-tuned checkpoint was exported to `raphael.onnx` and copied to the AGX Orin's voices directory before retirement.

---

## 3. How It Is Deployed & Wired Together

### Deployment Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-multimodal.yml` | AGX Orin | Original STT + TTS + Vision sidecar deployment |
| `deploy-orin-kokoro.yml` | AGX Orin | Kokoro-82M TTS with fitted DSP (replaces Piper) |
| `migrate-tier0-to-orin-nano.yml` | Orin Nano | Full Tier-0 migration: STT, Kokoro TTS, RAG |
| `deploy_raphael_tts_ubuntu.yml` | thinkpad-p53 | Legacy Piper TTS server (retired) |
| `deploy_raphael_tts_alpine.yml` | pi4-worker-01 | Legacy native Alpine Piper TTS (retired) |
| `migrate-raphael-voice.yml` | thinkpad-p53 → agx-orin | Export fine-tuned voice, deploy, retire legacy |
| `nightly-tts-train.yml` | Orin Nano | GPT-SoVITS autonomous optimizer + timer |

### Directory Layout on Orin Nano

```
/opt/raphael-multimodal/
├── venv/                          # Shared Python venv
├── stt/
│   └── server.py                  # faster-whisper STT (port 8001)
├── tts/
│   ├── server.py                  # Kokoro-82M TTS (port 8880)
│   ├── kokoro/
│   │   ├── kokoro-v1.0.onnx       # Model weights (~300 MB)
│   │   ├── voices-v1.0.bin        # Voice embeddings bundle
│   │   └── raphael_dsp.json       # Fitted DSP parameters
│   └── voices/
│       ├── raphael.onnx           # Fine-tuned voice (legacy export)
│       └── raphael.onnx.json
```

### Data Flow

1. **Raphael's core brain** (LLM on AGX Orin or Orin Nano router) generates a text response.
2. The core calls `TTS_URL` (`http://192.168.1.116:8880/v1/audio/speech`) with the text payload.
3. The Kokoro server lazily loads the ONNX model on first request via `get_engine()`, synthesizes audio at speed 0.96 using voice `af_aoede`, then applies `apply_raphael_dsp()` — pitch resampling, pre-emphasis, multi-tap delay, and stereo widening — returning a 16-bit stereo WAV.
4. For **incoming voice input**, audio is sent to `STT_URL` (`http://192.168.1.116:8001/v1/audio/transcriptions`) as a multipart file upload. faster-whisper transcribes it with the homelab vocabulary prompt, returning text that feeds back into the LLM pipeline.

### Key Implementation Details

- **Lazy model loading:** Both STT and TTS servers load their models on first request (singleton pattern via global `_kokoro` / module-level `model`), avoiding startup latency and memory waste if a service isn't immediately needed.
- **DSP as JSON:** The DSP parameters are stored in `raphael_dsp.json` and loaded at runtime, allowing tuning without code changes.
- **Voice aliasing:** The TTS server maps multiple voice name aliases to a single Kokoro voice, simplifying client configuration.
- **Sudo scoping:** The nightly training service has narrowly scoped passwordless sudo — only `gpt-sovits-backend` and `raphael-tts` systemctl commands are permitted, preventing privilege escalation.
- **Model download safety:** Playbooks use `creates:` guards and size checks (`< 1000000` bytes) to avoid re-downloading or corrupting large model files on re-runs.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 09:47 PM EST.*
