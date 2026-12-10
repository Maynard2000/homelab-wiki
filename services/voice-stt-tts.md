# Service Deep-Dive: Speech-to-Text (STT) & Text-to-Speech (TTS)

## Overview

The homelab's voice pipeline gives Raphael the ability to **hear** (STT) and **speak** (TTS). Both capabilities run as FastAPI sidecar services on the Orin Nano (`192.168.1.116`), with historical deployments also on the AGX Orin (`192.168.1.128`). The services expose OpenAI-compatible endpoints so the rest of the stack can call them with standard client libraries.

---

## 1. What Is Installed & Configured

| Component | Engine | Host (`IP`) | Port |
|---|---|---|---|
| **STT** | faster-whisper (`small.en`, int8) | `orin-nano` (`192.168.1.116`) | 8001 |
| **TTS (primary)** | Kokoro-82M ONNX + fitted DSP | `orin-nano` (`192.168.1.116`) | 8880 |
| **TTS (legacy)** | Piper `en_US-amy-medium` ONNX | `thinkpad-p53` / `worker-01` | varies |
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

The TTS sidecar synthesizes speech from text using **Kokoro-82M**, an ONNX-exported neural TTS model. What makes it "Raphael's voice" is a **mathematically fitted DSP layer** (`raphael_dsp.json`) applied post-synthesis:

- **Pitch lift** (1.08×) raises the fundamental frequency slightly
- **Pre-emphasis** (0.085) boosts high-frequency consonants for clarity
- **Three-tap reverb** at 8.0 / 15.5 / 24.0 ms with decreasing gains (0.315 → 0.216 → 0.128) adds spatial depth
- **Stereo widening** (6.8 ms) creates a subtle stereo image

The DSP parameters were optimized to achieve an MSE loss of 0.201 against a target voice profile.

- **Endpoint:** `POST /v1/audio/speech` (OpenAI-compatible)
- **Health:** `GET /health`
- **Config reference:** `TTS_URL` in `config.py` points to `http://{ORIN_NANO_HOST}:8880/v1/audio/speech`

### Legacy Piper TTS (Worker Nodes)

Before Kokoro, Raphael's voice ran on worker nodes using **Piper** with the `en_US-amy-medium` ONNX model. Two deployment variants exist:

- **Ubuntu (`thinkpad-p53`):** `deploy_raphael_tts_ubuntu.yml` installs `onnxruntime-gpu`, runs a raw `ThreadingHTTPServer` with CUDA inference, and uses `espeak-ng` for phoneme ID mapping.
- **Alpine (`worker-01`):** `deploy_raphael_tts_alpine.yml` uses native `apk` packages (`py3-onnxruntime`, `py3-numpy`, `espeak-ng`) — zero C++ compilation required.

Both deploy to `/opt/raphael-tts/` and include a reference audio extractor script (`extract_ref.sh`) that pulls a clip from a YouTube source, applies highpass/lowpass filtering and loudness normalization, and saves it as `raphael_ref_predator.wav`.

> **Note:** The `migrate-raphael-voice.yml` playbook retires these legacy services — it stops and disables `raphael-tts` on both `thinkpad-p53` and `worker-01`, then deploys the fine-tuned ONNX voice to the AGX Orin.

### Autonomous Voice Optimizer

A nightly training job runs on `orin-nano` via `raphael-tts-nightly-train.service` (triggered by a 03:00 AM systemd timer). It executes `autonomous_voice_optimizer.py` from `/opt/raphael-tts-dataset/train_sage/`, which uses GPT-SoVITS to iteratively refine voice quality. A sudoers rule (`/etc/sudoers.d/raphael-tts-train`) grants `maynard` passwordless control over only the `gpt-sovits-backend` and `raphael-tts` systemd units.

---

## 3. How It's Deployed & Wired Together

### Deployment Playbooks

| Playbook | Target Host | Purpose |
|---|---|---|
| `deploy-orin-multimodal.yml` | `agx-orin` | Initial STT + TTS + Vision sidecars |
| `deploy-orin-kokoro.yml` | `agx-orin` | Kokoro-82M TTS with DSP |
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` | Full Tier-0 migration (STT, TTS, RAG) |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper TTS (Ubuntu) |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Legacy Piper TTS (Alpine) |
| `migrate-raphael-voice.yml` | `thinkpad-p53` → `agx-orin` → `worker-01` | Voice migration & retirement |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS nightly optimizer |

### Systemd Units (Orin Nano)

From `profile_infra.yaml`, the Orin Nano runs these voice-related units:

- **`raphael-stt.service`** — port `8001`, state: enabled
- **`raphael-tts.service`** — port `8880`, state: enabled
- **`raphael-tts-nightly-train.service`** — oneshot, timer at 03:00

### Data Flow

1. **Audio in → STT:** An audio file is POSTed to `orin-nano:8001/v1/audio/transcriptions`. Faster-whisper transcribes it and returns text.
2. **Text out → TTS:** Text is POSTed to `orin-nano:8880/v1/audio/speech`. Kokoro-82M generates raw audio, then the DSP layer (pitch, reverb, stereo) is applied. WAV bytes are returned.
3. **Config wiring:** `config.py` resolves both URLs via `ORIN_NANO_HOST` (default `192.168.1.116`), so any service importing `STT_URL` or `TTS_URL` automatically targets the correct

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 12:50 AM EST.*
