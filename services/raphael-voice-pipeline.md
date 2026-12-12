# Raphael Voice Pipeline – End-to-End Voice Orchestration

## Overview

The Raphael Voice Pipeline is a multi-node, Ansible-driven system that trains, fine-tunes, exports, and deploys a custom neural TTS voice for the homelab assistant. It leverages the **Piper** TTS framework, **ONNX Runtime**, and **Kokoro** to produce speech synthesis across heterogeneous hardware. The pipeline achieves **0.645 ECAPA-TDNN cosine similarity** against the 68-clip verified English dub centroid using a two-hop acoustic synthesis design with pre-cached, monotone-calibrated Great Sage openers.

---

## 1. What Is Installed & Configured

| Node | Role |
|------|------|
| `thinkpad-p53` | Training, export, TTS HTTP server |
| `agx-orin` | Kokoro TTS, fine-tuned voice, STT sidecar |
| `worker-01` | Lightweight CLI synthesis (Alpine) |

### Installed Components by Node

**`thinkpad-p53`** (Ubuntu – `deploy_raphael_tts_ubuntu.yml`)
- Piper base voice model (`en_US-amy-medium.onnx` + `.json`) in `/opt/piper/voices/`
- Python venv at `/opt/piper/venv` with `onnxruntime-gpu`, `numpy`
- TTS HTTP server (`/opt/piper/server.py`) on port **8880**
- Training pipeline (PyTorch Lightning) under `/opt/piper/piper-repo/`
- Export directory `/opt/raphael-tts/exported/`

**`agx-orin`** (Jetson – `deploy-orin-kokoro.yml`, `deploy-orin-multimodal.yml`)
- Kokoro TTS engine with DSP post-processing (`apply_raphael_dsp`)
- Fine-tuned `raphael.onnx` + `.json` in `/opt/raphael-multimodal/tts/voices/`
- TTS HTTP server on port **8880** (Kokoro-backed)
- Systemd unit `raphael-tts` – keeps TTS service running
- Systemd unit `raphael-stt` – faster-whisper STT sidecar (user: `maynard`)

**`worker-01`** (Alpine – `deploy_raphael_tts_alpine.yml`)
- Native Alpine packages: `py3-onnxruntime`, `py3-numpy`, `espeak-ng`, `ffmpeg`, `yt-dlp`
- Piper base voice model in `/opt/raphael-tts/models/`
- CLI synthesis wrapper (`raphael_speak.py`) in `/opt/raphael-tts/scripts/`
- Reference audio extractor (`extract_ref.sh`) for training data preparation

---

## 2. What Each Service Does (Plain English)

### Two-Hop Acoustic Synthesis

Raphael's speech is produced in two stages:

1. **Opener hop** – A pre-generated WAV file (one of 10 canonical Great Sage markers like `Notice.`, `Answer.`, `Affirmative.`) is served instantly from `/static/openers/` with zero synthesis latency, followed by a 380 ms cadence pause. These openers use comma-carrier prosody, 65% F0 pitch-contour flattening (via `parselmouth`), RVC v2 conversion, and Whisper `word_end` trimming.

2. **Body hop** – The spoken body text is synthesized on-the-fly by the active TTS engine (Piper on `thinkpad-p53`, Kokoro on `agx-orin`) and streamed back as a WAV response.

### Service Breakdown

- **`raphael-tts` (systemd)** – HTTP server exposing `POST /v1/audio/speech` and `GET /health`. Accepts JSON with an `input` text field, returns `audio/wav`. Runs on port 8880 on both `thinkpad-p53` and `agx-orin`.
- **`raphael-stt` (systemd, agx-orin only)** – A faster-whisper sidecar that transcribes incoming audio back to text, enabling full voice-in/voice-out loops.
- **Training pipeline (thinkpad-p53)** – PyTorch Lightning fine-tunes the base `en_US-amy-medium` model on custom Raphael audio data. Checkpoints land in `/opt/piper/piper-repo/lightning_logs/`.
- **Export pipeline (`migrate-raphael-voice.yml`)** – Finds the latest `.ckpt`, exports it to ONNX format (`raphael.onnx`), fetches it to a staging path, then pushes it to `agx-orin` and restarts the TTS service.

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

```
┌─────────────────┐    Ansible     ┌─────────────────┐
│  homelab-iac/   │ ──────────────▶│  thinkpad-p53   │
│  playbooks/     │                │  (training)     │
└─────────────────┘                └────────┬────────┘
                                            │ fetch + copy
                                            ▼
                                   ┌─────────────────┐
                                   │    agx-orin     │
                                   │  (inference)    │
                                   └─────────────────┘
                                            │
                                            ▼ (legacy retire)
                                   ┌─────────────────┐
                                   │    worker-01    │
                                   │  (CLI only)     │
                                   └─────────────────┘
```

### Key Playbooks

| Playbook | Target | Purpose |
|----------|--------|---------|
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Full TTS server + training env |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Lightweight CLI synthesis |
| `deploy-orin-kokoro.yml` | `agx-orin` | Kokoro TTS engine |
| `deploy-orin-multimodal.yml` | `agx-orin` | Multimodal (TTS + STT) |
| `migrate-raphael-voice.yml` | All three | Export → deploy → retire |

### Ports & Endpoints

- **Port 8880** – TTS HTTP API on `thinkpad-p53` and `agx-orin`
  - `GET /health` → JSON status with `voice_loaded` boolean
  - `POST /v1/audio/speech` → accepts `{"input": "text"}`, returns WAV bytes

### Data Flow (Migration)

1. `migrate-raphael-voice.yml` runs on `thinkpad-p53`: finds newest `.ckpt` (excluding the base model), exports via `piper.train.export_onnx`.
2. Artifacts (`raphael.onnx`, `raphael.onnx.json`) are fetched to `/tmp/raphael-voice/` on the control node.
3. Second play copies them to `agx-orin:/opt/raphael-multimodal/tts/voices/`, restarts `raphael-tts`, and verifies health.
4. Third play stops/disables legacy `raphael-tts` on `worker-01` (retired from active service).

### Systemd Units

| Unit | Node | User | Description |
|------|------|------|-------------|
| `raphael-tts` | `agx-orin` | `maynard` | Kokoro TTS HTTP server |
| `raphael-stt` | `agx-orin` | `maynard` | faster-whisper STT sidecar |

On `thinkpad-p53`, the TTS server runs directly via `server.py` (no systemd unit post-migration; the legacy unit is explicitly disabled by `migrate-raphael-voice.yml`).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 12:30 AM EST.*
