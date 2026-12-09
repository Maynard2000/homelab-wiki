# Service Deep-Dive: Speech-to-Text (STT) & Text-to-Speech (TTS)

## Overview

The homelab's voice pipeline gives Raphael the ability to **hear** (STT) and **speak** (TTS). Both capabilities run as FastAPI sidecar services on the Orin Nano (`192.168.1.116`), with historical deployments also on the AGX Orin (`192.168.1.128`). The services expose OpenAI-compatible endpoints so the rest of the stack can call them with standard client libraries.

---

## 1. What Is Installed & Configured

| Component | Engine | Host (`IP`) | Port |
|---|---|---|---|
| **STT** | faster-whisper (`small.en`, int8) | `orin-nano` (`192.168.1.116`) | 8001 |
| **TTS (primary)** | Kokoro-82M ONNX + fitted DSP | `orin-nano` (`192.168.1.116`) | 8880 |
| **TTS (legacy)** | Piper `en_US-amy-medium` ONNX | `thinkpad-p53` / `pi4-worker-01` | varies |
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

The TTS sidecar synthesizes speech from text using **Kokoro-82M**, an ONNX-exported neural TTS model. Raw model output is then post-processed through a **fitted DSP chain** ("Great Sage Crystalline DSP") that applies pitch lift, pre-emphasis, multi-tap reverb, and stereo widening to give Raphael's voice a distinctive character.

- **Endpoint:** `POST /v1/audio/speech` (OpenAI-compatible)
- **Health:** `GET /health`
- **Config reference:** `TTS_URL` in `config.py` points to `http://{ORIN_NANO_HOST}:8880/v1/audio/speech`

**DSP parameters** (stored in `/opt/raphael-multimodal/tts/kokoro/raphael_dsp.json`):

- `pitch_lift`: 1.08 (subtle pitch increase)
- `pre_emphasis`: 0.085 (high-frequency crispness)
- `taps_ms`: [8.0, 15.5, 24.0] with gains [0.315, 0.2163, 0.1275] (reverb taps)
- `stereo_ms`: 6.8 (stereo width)

### Legacy Piper TTS (Worker Nodes)

Earlier deployments used **Piper** with the `en_US-amy-medium` ONNX voice model on `thinkpad-p53` and `pi4-worker-01`. These have been **retired** via the `migrate-raphael-voice.yml` playbook, which stops and disables the `raphael-tts` systemd unit on both nodes. The fine-tuned checkpoint was exported to ONNX and deployed to the AGX Orin's voice directory.

### Nightly Voice Training — GPT-SoVITS

An **autonomous voice optimizer** runs nightly at 03:00 on `orin-nano` via the `raphael-tts-nightly-train` systemd timer. It uses GPT-SoVITS to iteratively improve voice quality. A sudoers rule (`/etc/sudoers.d/raphael-tts-train`) grants passwordless `systemctl` control over `gpt-sovits-backend` and `raphael-tts` services only.

---

## 3. How It's Deployed & Wired Together

### Deployment Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-multimodal.yml` | `agx-orin` | Initial STT + TTS + Vision deploy |
| `deploy-orin-kokoro.yml` | `agx-orin` | Kokoro-82M TTS with DSP |
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` | Full Tier-0 migration |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS training timer |
| `migrate-raphael-voice.yml` | `thinkpad-p53` → `agx-orin` | Voice export & retirement |

### Data Flow

1. **Audio in** → STT server receives WAV/MP3 via multipart upload → faster-whisper transcribes → JSON text response.
2. **Text out** → TTS server receives text + voice params → Kokoro-82M generates raw audio → DSP chain applies pitch/reverb/stereo → WAV bytes returned.
3. **Config wiring** → `config.py` resolves `STT_URL` and `TTS_URL` from `ORIN_NANO_HOST` env var (default `192.168.1.116`), so any service calling Raphael's voice pipeline hits the correct node automatically.

### Key File Paths on `orin-nano` (`192.168.1.116`)

- **STT server:** `/opt/raphael-multimodal/stt/server.py`
- **TTS server:** `/opt/raphael-multimodal/tts/server.py`
- **Kokoro model:** `/opt/raphael-multimodal/tts/kokoro/kokoro-v1.0.onnx`
- **Voices bundle:** `/opt/raphael-multimodal/tts/kokoro/voices-v1.0.bin`
- **DSP config:** `/opt/raphael-multimodal/tts/kokoro/raphael_dsp.json`
- **Shared venv:** `/opt/raphael-multimodal/venv`

### Systemd Units

- `raphael-tts` — main TTS service (restarted after voice migration)
- `raphael-tts-nightly-train` — oneshot service triggered by timer at 03:00 daily
- `gpt-sovits-backend` — GPT-SoVITS inference backend for training pipeline

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 04:44 PM EST.*
