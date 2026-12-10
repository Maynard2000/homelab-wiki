# Service Deep-Dive: Speech-to-Text (STT) & Text-to-Speech (TTS)

## Overview

The homelab's voice pipeline gives Raphael the ability to **hear** (STT) and **speak** (TTS). Both capabilities run as FastAPI sidecar services on the Orin Nano (`192.168.1.116`), with historical deployments also on the AGX Orin (`192.168.1.128`). The services expose OpenAI-compatible endpoints so the rest of the stack can call them with standard client libraries.

---

## 1. What Is Installed & Configured

| Component | Engine | Host (`IP`) | Port |
|---|---|---|---|
| **STT** | faster-whisper (`small.en`, int8) | `orin-nano` (`192.168.1.116`) | 8001 |
| **TTS (primary)** | Kokoro-82M ONNX + fitted DSP | `orin-nano` (`192.168.1.116`) | 8880 |
| **TTS (legacy)** | Piper `en_US-amy-medium` ONNX | `worker-01` | varies |
| **Voice training** | GPT-SoVITS autonomous optimizer | `orin-nano` (`192.168.1.116`) | — |

All services live under `/opt/raphael-multimodal/` with a shared Python venv at `/opt/raphael-multimodal/venv`.

---

## 2. What Each Service Does in Plain English

### Speech-to-Text (STT) — Port 8001

The STT sidecar accepts an audio file upload and returns a transcription. It uses **faster-whisper** running the `small.en` model at int8 precision, which balances accuracy and speed on Jetson hardware. A **homelab vocabulary prompt** is baked in so domain-specific terms (SeaweedFS, Proxmox, Tailscale, etc.) are recognized correctly rather than misheard.

- **Endpoint:** `POST /v1/audio/transcriptions` (OpenAI-compatible)
- **Health:** `GET /health` → `{"status": "ok", "node": "orin-nano", "model": "small.en"}`
- **Config reference:** `STT_URL` in `config.py` points to `http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions`

### Text-to-Speech (TTS) — Port 8880

The TTS sidecar synthesizes speech from text using the **Kokoro-82M** ONNX model. Raw model output is post-processed through a **mathematically fitted DSP chain** ("Great Sage Crystalline DSP") that applies pitch lift, pre-emphasis, multi-tap reverb, and stereo widening to give Raphael's voice a distinctive character.

- **Endpoint:** `POST /v1/audio/speech` (OpenAI-compatible)
- **Health:** `GET /health`
- **Config reference:** `TTS_URL` in `config.py` points to `http://{ORIN_NANO_HOST}:8880/v1/audio/speech`

**DSP parameters** (stored in `/opt/raphael-multimodal/tts/kokoro/raphael_dsp.json`):

| Parameter | Value | Effect |
|---|---|---|
| `pitch_lift` | 1.08 | Slight pitch increase |
| `pre_emphasis` | 0.085 | High-frequency crispness |
| `taps_ms` | 8.0, 15.5, 24.0 | Multi-tap reverb delays |
| `gains` | 0.315, 0.2163, 0.1275 | Tap amplitude decay |
| `stereo_ms` | 6.8 | Stereo width offset |
| `mse_loss` | 0.20101 | Fit quality metric |

### Legacy TTS — Piper on Worker Nodes

A secondary Piper-based TTS runs on worker nodes (`worker-01`, `thinkpad-p53`) using the `en_US-amy-medium` ONNX voice model. This is being retired in favor of the Kokoro pipeline on Orin Nano. The `migrate-raphael-voice.yml` playbook handles exporting fine-tuned checkpoints from `thinkpad-p53`, deploying them to the AGX Orin, and stopping the legacy `raphael-tts` systemd service on `worker-01`.

### Autonomous Voice Optimizer — Nightly Training

A **GPT-SoVITS** autonomous optimizer runs nightly at 03:00 on `orin-nano` via the `raphael-tts-nightly-train` systemd timer. It lives at `/opt/raphael-tts-dataset/train_sage/autonomous_voice_optimizer.py` and can restart both `gpt-sovits-backend` and `raphael-tts` services via a scoped sudoers rule (`/etc/sudoers.d/raphael-tts-train`).

---

## 3. How It Is Deployed & Wired Together

### Deployment Playbooks

| Playbook | Target Host | Purpose |
|---|---|---|
| `deploy-orin-multimodal.yml` | `agx-orin` (`192.168.1.128`) | Original STT + TTS + vision deploy |
| `deploy-orin-kokoro.yml` | `agx-orin` (`192.168.1.128`) | Kokoro-82M TTS with DSP |
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` (`192.168.1.116`) | Full Tier-0 migration (STT, TTS, RAG) |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Alpine-native Piper TTS |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Ubuntu Piper TTS server |
| `nightly-tts-train.yml` | `orin-nano` (`192.168.1.116`) | Nightly voice optimizer timer |
| `migrate-raphael-voice.yml` | multi-host | Export fine-tuned voice, retire legacy |

### Data Flow

1. **Audio in → STT:** Caller POSTs audio to `orin-nano:8001/v1/audio/transcriptions`. The server writes a temp file, runs faster-whisper with the homelab vocabulary prompt, and returns JSON transcription.

2. **Text → TTS:** Caller POSTs text to `orin-nano:8880/v1/audio/speech`. The server lazily loads the Kokoro ONNX engine and voices bundle, synthesizes raw audio, then applies the DSP chain (pitch lift → pre-emphasis → multi-tap reverb → stereo widening) and returns WAV bytes.

3. **Nightly training:** The `raphael-tts-nightly-train.timer` fires at 03:00, runs the autonomous optimizer which may retrain voice models and restart the TTS service to pick up changes.

### Key File Paths

- **STT server:** `/opt/raphael-multimodal/stt/server.py`
- **TTS server:** `/opt/raphael-multimodal/tts/server.py`
- **Kokoro model:** `/opt/raphael-multimodal/tts/kokoro/kokoro-v1.0.onnx`
- **Voices bundle:** `/opt/raphael-multimodal/tts/kokoro/voices-v1.0.bin`
- **DSP config:** `/opt/raphael-multimodal/tts/kokoro/raphael_dsp.json`
- **Shared venv:** `/opt/raphael-multimodal/venv`
- **Nightly optimizer:** `/opt/raphael-t

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 04:21 PM EST.*
