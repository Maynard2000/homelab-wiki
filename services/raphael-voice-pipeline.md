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

## 2. What Each Service/Component Does

### TTS HTTP Server (port 8880)

Both `thinkpad-p53` and `agx-orin` expose a `/v1/audio/speech` endpoint. A POST request containing `{ "input": "text" }` returns a WAV audio buffer. The server loads the ONNX model into an inference session at startup and keeps it warm in memory. A `/health` endpoint reports `{"status": "ok", "voice_loaded": true}` for readiness probes.

### Two-Hop Acoustic Synthesis

Responses open with one of **10 canonical Great Sage markers** (`Notice.`, `Answer.`, `Affirmative.`, `Confirmed.`, `Understood.`, `Report.`, `Warning.`, `Negative.`, `Error.`, `Query.`). Each opener is a pre-generated WAV file served from `/static/openers/` with **0 ms latency**, followed by a **380 ms cadence pause**. The spoken body is then synthesized by the TTS engine. Openers use comma-carrier prosody, 65% F0 pitch-contour flattening (via `parselmouth`), RVC v2 conversion, and Whisper `word_end` trimming.

### STT Sidecar (`raphael-stt`)

A `faster-whisper` service runs on `agx-orin` under user `maynard`, providing speech-to-text transcription as a companion to the TTS pipeline.

### CLI Synthesis Wrapper (`worker-01`)

`raphael_speak.py` runs ONNX inference directly via `onnxruntime` without an HTTP server—suitable for lightweight, on-demand synthesis on resource-constrained Alpine nodes.

### Reference Audio Extractor

`extract_ref.sh` uses `yt-dlp` to download a specific YouTube segment, then applies `ffmpeg` filtering (highpass 120 Hz, lowpass 8 kHz, loudness normalization to −16 LUFS) to produce a clean 22 kHz mono reference clip.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target | Purpose |
|----------|--------|---------|
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Full TTS server + training env |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Native Alpine CLI synthesis |
| `deploy-orin-kokoro.yml` | `agx-orin` | Kokoro TTS engine |
| `deploy-orin-multimodal.yml` | `agx-orin` | Multimodal + STT sidecar |
| `migrate-raphael-voice.yml` | all three | Export → deploy fine-tuned voice |

### Voice Migration Flow (`migrate-raphael-voice.yml`)

1. **Export** – On `thinkpad-p53`, find the latest PyTorch Lightning `.ckpt` checkpoint, export it to `raphael.onnx` via `piper.train.export_onnx`, and copy the config JSON alongside it.
2. **Fetch** – `ansible.builtin.fetch` pulls both files to `ai-master` staging at `/tmp/raphael-voice/`.
3. **Deploy** – Copy `raphael.onnx` + `.json` to `agx-orin:/opt/raphael-multimodal/tts/voices/`, restart `raphael-tts`, and verify health via `http://localhost:8880/health`.
4. **Retire** – Stop and disable legacy `raphael-tts` systemd units on `thinkpad-p53` and `worker-01`.

### Systemd Units

- **`raphael-tts`** – Runs the TTS HTTP server (port 8880). Active on `agx-orin`; disabled on `thinkpad-p53` and `worker-01` after migration.
- **`raphael-stt`** – Runs `faster-whisper` sidecar on `agx-orin` under user `maynard`.

### Data Flow Summary

```
User text → Frontend Cue Splitter (static/app.js)
  → Pre-cached opener WAV (0 ms) + 380 ms pause
  → POST /v1/audio/speech → agx-orin:8880 (Kokoro/Piper ONNX)
  → WAV response → DSP post-processing → Speaker output
```

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| TTS | Text-to-Speech | Core function—converts text to natural speech |
| STT | Speech-to-Text | Companion service for voice input transcription |
| ONNX | Open Neural Network Exchange | Portable model format enabling cross-hardware inference |
| DSP | Digital Signal Processing | Post-processing (pitch, loudness) applied to synthesized audio |
| CLI | Command-Line Interface | `worker-01` uses CLI synthesis instead of HTTP server |
| IAC | Infrastructure as Code | Ansible playbooks define all deployments declaratively |
| F0 | Fundamental Frequency | Pitch contour; flattened 65% for monotone opener calibration |
| RVC | Retrieval-based Voice Conversion | Converts reference audio to Raphael's voice character |
| LUFS | Loudness Units relative to Full

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 05:33 AM EST.*
