# Service Deep-Dive: Speech-to-Text (STT) & Text-to-Speech (TTS)

## Overview

The homelab's voice pipeline gives Raphael the ability to **hear** (STT) and **speak** (TTS). Both capabilities run as FastAPI sidecar services on the Orin Nano (`192.168.1.116`), with a downstream neural voice conversion hop on the z170n (`192.168.1.103`). The services expose OpenAI-compatible endpoints so the rest of the stack can call them with standard client libraries.

---

## 1. What Is Installed & Configured

| Component | Engine | Host (`IP`) | Port |
|---|---|---|---|
| **STT** | faster-whisper (`small.en`, int8) | `orin-nano` (`192.168.1.116`) | 8001 |
| **TTS (primary)** | Kokoro-82M ONNX + fitted DSP | `orin-nano` (`192.168.1.116`) | 8880 |
| **RVC (voice conv.)** | RVC v2 `great_sage_en` | `z170n` (`192.168.1.103`) | 8890 |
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

The TTS sidecar synthesizes speech from text using **Kokoro-82M**, an 82-million-parameter ONNX model. It runs with voice `af_aoede` at speed 0.94, producing 24 kHz mono WAV output with ~1.7 s synthesis latency. A **mathematically fitted DSP layer** (`raphael_dsp.json`) applies pitch lift (1.08×), pre-emphasis, multi-tap reverb, and stereo widening to shape the raw Kokoro output into the "Great Sage" persona voice.

- **Endpoint:** `POST /v1/audio/speech` (OpenAI-compatible)
- **Health:** `GET /health`
- **Config reference:** `TTS_URL` in `config.py` points to `http://{ORIN_NANO_HOST}:8880/v1/audio/speech`
- **DSP parameters:** pitch_lift 1.08, pre_emphasis 0.085, three reverb taps at 8/15.5/24 ms, stereo width 6.8 ms, MSE loss 0.201

### Neural Voice Conversion (RVC) — Port 8890

A second hop on z170n applies **Retrieval-based Voice Conversion (RVC) v2** using a custom model (`great_sage_en.pth` + `.index`) trained for 400 epochs on 68 verified English dub clips. It runs at 40 kHz with IVF298 indexing on CUDA GPU, co-resident with `llama-server.service` at ~10,485 / 11,264 MiB VRAM.

### Autonomous Voice Training — GPT-SoVITS

A nightly systemd timer (`raphael-tts-nightly-train.timer`, fires at 03:00) runs `autonomous_voice_optimizer.py` on the Orin Nano. It can start/stop `gpt-sovits-backend` and `raphael-tts` via passwordless sudoers rules scoped to those two services only.

---

## 3. How It Is Deployed & Wired Together

### Deployment Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-multimodal.yml` | `agx-orin` | STT + TTS + Vision sidecars |
| `deploy-orin-kokoro.yml` | `agx-orin` | Kokoro-82M model + DSP server |
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` | Full Tier-0 stack (STT, TTS, RAG) |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS training timer |
| `migrate-raphael-voice.yml` | `thinkpad-p53` → `agx-orin` | Export fine-tuned ONNX voice |

### Data Flow (Voice Output Pipeline)

1. **Opener playback** — Pre-recorded WAV files served from `/static/openers/` at 0 ms latency, followed by a 380 ms cadence pause.
2. **Hop 1 — Base synthesis** (`orin-nano:8880`) — Kokoro-82M generates 24 kHz mono WAV (~1.7 s).
3. **Hop 2 — Voice conversion** (`z170n:8890`) — RVC v2 resamples to 40 kHz with the Great Sage timbre.

The spoken body is capped to the first 2 declarative sentences (≤260 characters) and fetched in parallel while the opener plays.

### Key Ports & Endpoints

- **STT:** `orin-nano:8001` — `POST /v1/audio/transcriptions`
- **TTS:** `orin-nano:8880` — `POST /v1/audio/speech`
- **RVC:** `z170n:8890` — neural voice conversion

### Systemd Units

- `raphael-tts.service` — Kokoro TTS server on Orin Nano
- `raphael-rvc.service` — RVC voice conversion on z170n
- `raphael-tts-nightly-train.service` — oneshot training job (timer-triggered at 03:00)

### Shared Venv & Dependencies

The multimodal venv at `/opt/raphael-multimodal/venv` installs: `fastapi`, `uvicorn[standard]`, `python-multipart`, `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, `numpy`. System packages include `ffmpeg` and `libsndfile1` for audio I/O.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **STT** | Speech-to-Text | Converts audio input into transcribed text for Raphael to process |
| **TTS** | Text-to-Speech | Converts Raphael's text responses into audible speech output |
| **RVC** | Retrieval-based Voice Conversion | Second-hop neural model that transforms generic TTS output into the Great Sage persona voice |
| **ONNX** | Open Neural Network Exchange | Portable model format

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 03:52 AM EST.*
