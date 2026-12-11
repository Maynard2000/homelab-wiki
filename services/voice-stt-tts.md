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

The TTS sidecar synthesizes speech from text using **Kokoro-82M**, an 82-million-parameter ONNX model. A custom **Great Sage DSP** layer is applied on top — mathematically fitted parameters (pitch lift, pre-emphasis, multi-tap reverb, stereo widening) that shape the raw Kokoro output into Raphael's signature "crystalline" voice.

- **Endpoint:** `POST /v1/audio/speech` (OpenAI-compatible)
- **Health:** `GET /health`
- **Default voice:** `af_aoede`, speed `0.94`
- **Output:** 24 kHz mono WAV (~1.7 s synthesis latency)
- **Config reference:** `TTS_URL` in `config.py` points to `http://{ORIN_NANO_HOST}:8880/v1/audio/speech`
- **DSP parameters** are stored in `/opt/raphael-multimodal/tts/kokoro/raphael_dsp.json` (pitch lift 1.08, MSE loss 0.20101)

### RVC Neural Voice Conversion — Port 8890

A second hop on the z170n takes the Kokoro output and applies **Retrieval-based Voice Conversion (RVC) v2** using the `great_sage_en` model. This was trained for 400 epochs on 68 verified Mallorie Rodak English dub clips (IVF298 index, 40 kHz). It runs on CUDA GPU co-resident with `llama-server.service` at roughly 10,485 / 11,264 MiB VRAM.

- **Model files:** `great_sage_en.pth` + `great_sage_en.index`
- **Runtime:** `cuda:0`, `is_half=True`, CUDA graph capture disabled

### Autonomous Nightly Voice Optimizer

A **GPT-SoVITS**-based training loop runs nightly at 03:00 via `raphael-tts-nightly-train.timer` (systemd oneshot). It deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/` on the Orin Nano. A scoped sudoers rule (`/etc/sudoers.d/raphael-tts-train`) allows the optimizer to restart `gpt-sovits-backend` and `raphael-tts` without a password.

---

## 3. How It Is Deployed & Wired Together

### Deployment Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-multimodal.yml` | `agx-orin` | STT + TTS + Vision sidecars |
| `deploy-orin-kokoro.yml` | `agx-orin` | Kokoro-82M ONNX TTS + DSP |
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` | Full Tier-0 stack (STT, TTS, RAG) |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS optimizer + timer |
| `migrate-raphael-voice.yml` | `thinkpad-p53` → `agx-orin` | Export fine-tuned ONNX, deploy |

### Data Flow (Voice Output Pipeline)

1. **Opener playback** — Pre-recorded WAV openers served from `/static/openers/` with Whisper `word_end` trimming and a 380 ms cadence pause.
2. **Hop 1 — Base Prosody** (`orin-nano:8880`) — Kokoro-82M synthesizes the spoken body (capped to first 2 declarative sentences, ≤260 chars) in parallel while the opener plays.
3. **Hop 2 — Neural Voice Conversion** (`z170n:8890`) — RVC v2 converts the Kokoro output to the Great Sage persona voice.

### Key Ports & Endpoints

- **STT:** `orin-nano:8001` → `POST /v1/audio/transcriptions`
- **TTS:** `orin-nano:8880` → `POST /v1/audio/speech`
- **RVC:** `z170n:8890` → voice conversion inference

### Systemd Units

- `raphael-tts.service` — Kokoro TTS server on Orin Nano
- `raphael-rvc.service` — RVC voice conversion on z170n
- `raphael-tts-nightly-train.service` / `.timer` — Nightly GPT-SoVITS optimizer (03:00 daily)

### Shared Python Environment

All STT and TTS packages (`faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, `numpy`, `fastapi`, `uvicorn`) are installed into a single venv at `/opt/raphael-multimodal/venv`, created by the `migrate-tier0-to-orin-nano.yml` playbook. System dependencies (`ffmpeg`, `libsndfile1`) are installed via `apt`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 07:36 AM EST.*
