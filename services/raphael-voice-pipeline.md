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
- Voice model in `/opt/raphael-tts/models/`
- CLI synthesis wrapper `raphael_speak.py` in `/opt/raphael-tts/scripts/`
- Reference audio extractor `extract_ref.sh` (yt-dlp + ffmpeg pipeline)

---

## 2. What Each Service Does (Plain English)

### Two-Hop Acoustic Synthesis

Raphael's voice is produced in two stages:

1. **Great Sage Openers** – Ten canonical markers (`Notice.`, `Answer.`, `Affirmative.`, `Confirmed.`, `Understood.`, `Report.`, `Warning.`, `Negative.`, `Error.`, `Query.`) are pre-generated WAV files served from `/static/openers/`. Each opener uses comma-carrier prosody, 65% F0 pitch-contour flattening (via `parselmouth`), RVC v2 conversion, and Whisper `word_end` trimming. They play instantly (0 ms) followed by a 380 ms cadence pause.

2. **Spoken Body** – The main response text is synthesized via the Kokoro/Piper engine on `agx-orin` or `thinkpad-p53`, producing natural-sounding speech that follows the opener's cadence.

### TTS HTTP Server (`/v1/audio/speech`)

Both `thinkpad-p53` and `agx-orin` expose a FastAPI-compatible endpoint at `POST /v1/audio/speech`. Callers send JSON with an `input` field; the server returns a WAV audio stream. A `/health` endpoint reports `{"status": "ok", "voice_loaded": true/false}`.

### STT Sidecar (`raphael-stt`)

On `agx-orin`, a faster-whisper service runs as a systemd unit under user `maynard`. It transcribes incoming audio into text for downstream processing (e.g., feeding the LLM harness).

### CLI Synthesis (`worker-01`)

`raphael_speak.py` uses ONNX Runtime + espeak-ng phonemization to produce speech locally without a network server—useful for lightweight or offline tasks.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target | Purpose |
|----------|--------|---------|
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Full server + training env |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Native Alpine CLI synth |
| `deploy-orin-kokoro.yml` | `agx-orin` | Kokoro TTS service |
| `deploy-orin-multimodal.yml` | `agx-orin` | Multimodal + STT sidecar |
| `migrate-raphael-voice.yml` | All three | Export → deploy fine-tuned voice |

### Voice Migration Flow (`migrate-raphael-voice.yml`)

1. **Export** – On `thinkpad-p53`, find the latest PyTorch Lightning `.ckpt` checkpoint, run `piper.train.export_onnx` to produce `raphael.onnx`, and copy the matching `raphael.onnx.json` config.
2. **Fetch** – `ansible.builtin.fetch` pulls both files to `/tmp/raphael-voice/` on the control node.
3. **Deploy** – Copy to `agx-orin:/opt/raphael-multimodal/tts/voices/`, restart `raphael-tts` systemd unit, verify health via `http://localhost:8880/health`.
4. **Retire** – Stop and disable legacy `raphael-tts` on `thinkpad-p53` and `worker-01`.

### Data Flow Summary

```
User text → Harness (4-phase state machine)
  → Great Sage opener (pre-cached WAV, 0ms)
  → POST /v1/audio/speech on agx-orin:8880
  → Kokoro engine + apply_raphael_dsp
  → WAV response → client playback
```

### Systemd Units on `agx-orin`

- **`raphael-tts.service`** – `Type=simple`, runs the Kokoro-backed HTTP server on port 8880.
- **`raphael-stt.service`** – `Type=simple`, `User=maynard`, runs faster-whisper for speech-to-text.

### Key Ports

- **8880/TCP** – TTS synthesis endpoint on both `thinkpad-p53` and `agx-orin`

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | Core function—converts text to Raphael's voice |
| **STT** | Speech-to-Text | Reverse pipeline; transcribes user audio via faster-whisper |
| **ONNX** | Open Neural Network Exchange | Portable model format; enables inference across CPU/GPU/Jetson |
| **DSP** | Digital Signal Processing | Post-processing (pitch, loudness) applied to synthesized audio |
| **F0** | Fundamental Frequency | Pitch contour; flattened 65% for monotone opener calibration |
| **RVC** | Retrieval-based Voice Conversion | Converts opener audio to target voice timbre |
| **ECAPA-TDNN** | Efficient Channel Attention Perceiver – Time-Delay Neural Network | Speaker verification model; measures 0.645 cosine similarity |
| **WAV** | Waveform Audio File Format | Output container for synthesized speech |
| **

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 04:51 PM EST.*
