# Voice & TTS Migration Playbooks

## Overview

The homelab's voice synthesis stack has evolved through several iterations—from a lightweight Piper-based TTS server on the Pi 4 to a full GPT-SoVITS v2 fine-tuning pipeline with autonomous nightly retraining on the Orin Nano. This page documents what is installed, what each component does, and how everything is wired together.

---

## 1. What Is Installed & Configured

| Component | Node | Purpose |
|-----------|------|---------|
| Piper TTS (legacy) | `pi4-worker-01` | Lightweight ONNX voice serving "Amy" model |
| Raphael TTS (Alpine ONNX) | `pi4-worker-01` | Native ONNX inference + audio extraction |
| GPT-SoVITS v2 Engine | `orin-nano` | Neural TTS with fine-tuned weights, port **9880** |
| Raphael TTS Sidecar | `orin-nano` | Fast Piper-based sidecar, port **8880** |
| Nightly Voice Optimizer | `orin-nano` | Retraining at 03:00 AM via systemd timer |

> **Note:** The `z170n` (GTX 1080 Ti) node referenced in earlier revisions has been removed from the TTS pipeline. All GPU training now runs on `orin-nano`.

---

## 2. What Each Service Does in Plain English

### Piper TTS Server (`/opt/piper/server.py` on `pi4-worker-01`)

A minimal Python HTTP server using `ThreadingHTTPServer` that loads the `en_US-amy-medium.onnx` voice model via `onnxruntime` and synthesizes speech from text requests. NumPy handles audio buffer manipulation. This is the original lightweight approach—fast and low-resource, but limited in voice quality. Deployed by `deploy_tts.yml`.

### Raphael TTS Sidecar (`orin-nano`)

A FastAPI application deployed via `deploy-orin-multimodal.yml` that serves the custom `raphael.onnx` voice model. It exposes:

- `GET /health` — returns status and whether the voice model is loaded
- `POST /v1/audio/speech` — accepts a `SpeechRequest` (input text, voice name, response format) and returns synthesized audio

The voice model lives at `/opt/raphael-multimodal/tts/voices/raphael.onnx` with its config alongside. It runs as the `raphael-tts` systemd service on port **8880**.

### GPT-SoVITS v2 Engine (`orin-nano`)

A full neural TTS engine deployed by `deploy-gpt-sovits.yml`. The playbook:

- Installs CUDA 12.6 libraries, cuDNN 9, and JetPack 6 PyTorch/Torchaudio wheels
- Clones the GPT-SoVITS repo to `/opt/gpt-sovits/repo`
- Creates a Python venv at `/opt/gpt-sovits/venv` with locked JetPack 6 CUDA wheels
- Runs as `gpt-sovits-backend` systemd service on port **9880**

### Fine-Tuning Pipeline (`run_sage_finetune.py`)

Deployed by `finetune-gpt-sovits.yml`, this script performs a 5-step fine-tuning process on `orin-nano`:

1. **Dataset prep** — extracts isolated vocal clips from `/opt/raphael-tts-dataset/isolated/`, applies highpass filtering and resampling to 32kHz mono WAV
2. **Phoneme & BERT feature extraction** — using Chinese RoBERTa and HuBERT pretrained models
3. **SoVITS (S2) training** — FP32 fine-tuning of the vocal synthesis model
4. **GPT (S1) training** — fine-tuning the text-to-phoneme sequence model
5. **Weight export** — copies final weights to `/opt/gpt-sovits/custom_weights/`

The playbook stops `raphael-tts` and `gpt-sovits-backend` during training to free the Orin Nano's unified memory, then restarts both services and waits for port 9880 to open.

### Autonomous Nightly Optimizer (`orin-nano`)

Deployed by `nightly-tts-train.yml`. Runs `autonomous_voice_optimizer.py` daily at **03:00 AM** via the `raphael-tts-nightly-train.timer` systemd unit. The optimizer can restart TTS services autonomously via a scoped sudoers rule (`/etc/sudoers.d/raphael-tts-train`) that grants `maynard` passwordless control over only `gpt-sovits-backend` and `raphael-tts` start/stop/restart.

---

## 3. How It's Wired Together

### Deployment Playbooks

| Playbook | Target | What It Does |
|----------|--------|--------------|
| `deploy_tts.yml` | `pi4-worker-01` | Pushes Piper server script |
| `deploy_raphael_tts_alpine.yml` | `pi4-worker-01` | Alpine ONNX TTS setup |
| `deploy-gpt-sovits.yml` | `orin-nano` | Full GPT-SoVITS install |
| `deploy-orin-multimodal.yml` | `orin-nano` | Raphael TTS sidecar |
| `finetune-gpt-sovits.yml` | `orin-nano` | Fine-tune on Sage clips |
| `nightly-tts-train.yml` | `orin-nano` | Nightly timer + optimizer |

### Key Ports & Services

- **Port 8880** — Raphael TTS sidecar (FastAPI, `raphael-tts.service`)
- **Port 9880** — GPT-SoVITS backend (`gpt-sovits-backend.service`)

### Data Flow

1. Text input arrives at the TTS sidecar (`:8880`) or GPT-SoVITS backend (`:9880`)
2. The sidecar uses the lightweight `raphael.onnx` Piper model for fast synthesis
3. The backend uses the full GPT-SoVITS v2 neural engine for higher-quality output
4. Nightly at 03:00, the optimizer retrains on updated clips, producing new weights in `/opt/gpt-sovits/custom_weights/`
5. After training, both services restart automatically to pick up the latest weights

### Systemd Units on `orin-nano`

- `raphael-tts.service` — sidecar inference server
- `gpt-sovits-backend.service` — neural TTS engine
- `raphael-tts-nightly-train.service` — oneshot training unit
- `raphael-tts-nightly-train.timer` — 03:00 AM daily trigger

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 02:27 AM EST.*
