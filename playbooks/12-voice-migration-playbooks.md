# Voice & TTS Migration Playbooks

## Overview

The homelab's voice synthesis stack has evolved from a lightweight Piper-based TTS server on the Pi 4 to a full GPT-SoVITS v2 fine-tuning pipeline with autonomous nightly retraining on the Orin Nano. This page documents what is installed, what each component does, and how everything is wired together.

---

## 1. What Is Installed & Configured

| Component | Node | Purpose |
|-----------|------|---------|
| Piper TTS (legacy) | `pi4-worker-01` | Lightweight ONNX "Amy" voice server |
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

The voice model is lazily loaded on first request from `/opt/raphael-multimodal/tts/voices/raphael.onnx`.

### GPT-SoVITS v2 Engine (`orin-nano`)

A neural TTS inference backend deployed via `deploy-gpt-sovits.yml`. It runs on port **9880** and uses fine-tuned weights produced by the Sage voice training pipeline. The engine is built from the `RVC-Boss/GPT-SoVITS` repository with JetPack 6 CUDA 12.6 PyTorch 2.8.0 wheels compiled for aarch64.

### Fine-Tuning Pipeline (`run_sage_finetune.py`)

A five-stage training script that:

1. Extracts isolated vocal clips from the Great Sage voice dataset
2. Preprocesses audio (highpass filter, 32 kHz mono PCM)
3. Runs phoneme/BERT feature extraction
4. Fine-tunes the SoVITS model (FP32)
5. Fine-tunes the GPT model and exports custom weights to `/opt/gpt-sovits/custom_weights`

Deployed and executed via `finetune-gpt-sovits.yml`, which stops inference services during training to free unified memory, then restarts them with new weights.

### Autonomous Nightly Optimizer (`orin-nano`)

Deployed by `nightly-tts-train.yml`. The `autonomous_voice_optimizer.py` script runs as a systemd oneshot service triggered daily at **03:00 AM** by `raphael-tts-nightly-train.timer`. It can restart `gpt-sovits-backend` and `raphael-tts` via passwordless sudo (scoped in `/etc/sudoers.d/raphael-tts-train`).

---

## 3. How It Is Deployed & Wired Together

### Playbooks

| Playbook | Target | Role |
|----------|--------|------|
| `deploy_tts.yml` | `pi4-worker-01` | Installs Piper server + Amy voice |
| `deploy-orin-multimodal.yml` | `orin-nano` | Deploys Raphael TTS sidecar |
| `deploy-gpt-sovits.yml` | `orin-nano` | Full GPT-SoVITS engine setup |
| `finetune-gpt-sovits.yml` | `orin-nano` | Runs Sage voice fine-tuning |
| `nightly-tts-train.yml` | `orin-nano` | Installs nightly retraining timer |

### Systemd Units on `orin-nano`

- **`raphael-tts`** — Raphael TTS sidecar (port 8880)
- **`gpt-sovits-backend`** — GPT-SoVITS inference (port 9880)
- **`raphael-tts-nightly-train.service`** — oneshot retraining job
- **`raphael-tts-nightly-train.timer`** — daily 03:00 AM trigger

### Data Flow

1. **Training data** lives at `/opt/raphael-tts-dataset/isolated/` (vocal stems) and `/opt/raphael-tts-dataset/train_sage/` (preprocessed wavs + logs).
2. **Fine-tuning** produces weights in `/opt/gpt-sovits/custom_weights/`.
3. **Inference** services load weights at startup; the nightly optimizer can trigger retraining and service restarts autonomously.
4. **Memory management**: `finetune-gpt-sovits.yml` explicitly stops both inference services before training and restarts them after, preventing OOM on the Orin Nano's unified memory.

### Key Paths

- GPT-SoVITS repo: `/opt/gpt-sovits/repo`
- Python venv: `/opt/gpt-sovits/venv`
- Raphael voices: `/opt/raphael-multimodal/tts/voices/`
- Training script: `/opt/raphael-tts-dataset/train_sage/run_sage_finetune.py`
- Nightly optimizer: `/opt/raphael-tts-dataset/train_sage/autonomous_voice_optimizer.py`

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 06:00 PM EST.*
