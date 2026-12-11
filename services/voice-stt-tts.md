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

The TTS sidecar synthesizes speech from text using **Kokoro-82M**, an 82-million-parameter ONNX model. A set of **mathematically fitted DSP parameters** (pitch lift, pre-emphasis, multi-tap reverb, stereo widening) are applied post-synthesis to shape the raw output into the "Great Sage" persona voice.

- **Endpoint:** `POST /v1/audio/speech` (OpenAI-compatible)
- **Health:** `GET /health`
- **Config reference:** `TTS_URL` in `config.py` points to `http://{ORIN_NANO_HOST}:8880/v1/audio/speech`
- **Output:** 24 kHz mono WAV (~1.7 s synthesis latency)
- **Default voice:** `af_aoede` at `speed=0.94`

### Neural Voice Conversion (RVC) — Port 8890

A second hop on the z170n applies **Retrieval-based Voice Conversion (RVC v2)** using a custom model (`great_sage_en.pth` + `.index`) trained for 400 epochs on 68 verified clips. This transforms the Kokoro output into the final target timbre. It runs on CUDA (`cuda:0`, `is_half=True`) co-resident with `llama-server.service` at ~10,485 / 11,264 MiB VRAM.

### Autonomous Voice Optimizer (Nightly Training)

A systemd oneshot service (`raphael-tts-nightly-train.service`) fires daily at **03:00 AM** on the Orin Nano. It runs `autonomous_voice_optimizer.py` from `/opt/raphael-tts-dataset/train_sage/`, which can start/stop `gpt-sovits-backend` and `raphael-tts` via passwordless sudo (scoped in `/etc/sudoers.d/raphael-tts-train`).

---

## 3. How It Is Deployed & Wired Together

### Deployment Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-multimodal.yml` | `agx-orin` | Initial STT + TTS + Vision deploy |
| `deploy-orin-kokoro.yml` | `agx-orin` | Kokoro-82M ONNX TTS upgrade |
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` | Full Tier-0 migration to Orin Nano |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS nightly optimizer |
| `migrate-raphael-voice.yml` | `thinkpad-p53` → `agx-orin` | Fine-tuned Piper voice export |

### Data Flow (Voice Pipeline)

1. **Opener playback** — Pre-recorded WAV from `/static/openers/` plays instantly (0 ms), followed by a 380 ms cadence pause.
2. **Hop 1 — Base Prosody** — The spoken body (capped to first 2 declarative sentences, ≤260 chars) is sent to `orin-nano:8880` (Kokoro). Synthesis runs in parallel while the opener plays.
3. **Hop 2 — Neural Conversion** — Kokoro's 24 kHz WAV is forwarded to `z170n:8890` (RVC v2) for timbre transfer to the final Great Sage voice.

### Systemd Units

- **`raphael-tts.service`** — Kokoro TTS sidecar on port 8880
- **`raphael-rvc.service`** — RVC voice conversion on z170n port 8890
- **`raphael-tts-nightly-train.service`** — Oneshot timer at 03:00 daily

### Key Configuration in `config.py`

```python
STT_URL = f"http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions"
TTS_URL = f"http://{ORIN_NANO_HOST}:8880/v1/audio/speech"
```

Both URLs resolve to `192.168.1.116` by default. The STT server code includes a hardcoded `HOMELAB_PROMPT` string that primes Whisper's decoder with correct spellings of infrastructure terms.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **STT** | Speech-to-Text | Converts audio input into transcribed text for Raphael to process |
| **TTS** | Text-to-Speech | Converts Raphael's text responses into audible speech |
| **RVC** | Retrieval-based Voice Conversion | Second-hop neural model that transforms Kokoro's base voice into the final Great Sage timbre |
| **ONNX** | Open Neural Network Exchange | Portable model format allowing inference across hardware without framework dependencies |
| **DSP** | Digital Signal Processing | Post-synthesis audio shaping (pitch, reverb, stereo) to personalize the voice |
| **MSE** | Mean Squared Error | Loss metric used to fit the DSP parameters to the target voice |
| **VRAM** | Video RAM | GPU memory; RVC and

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 12:07 AM EST.*
