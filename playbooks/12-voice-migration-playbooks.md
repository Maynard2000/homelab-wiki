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

The voice model is lazily loaded on first request from `/opt/raphael-multimodal/tts/voices/raphael.onnx` with its companion JSON config. Runs as the `raphael-tts` systemd service.

### GPT-SoVITS v2 Engine (`orin-nano`)

A full neural text-to-speech pipeline deployed via `deploy-gpt-sovits.yml`. Key details:

- Cloned from `RVC-Boss/GPT-SoVITS` (main branch) into `/opt/gpt-sovits/repo`
- Runs in a dedicated venv at `/opt/gpt-sovits/venv` with JetPack 6 CUDA 12.6 PyTorch 2.8.0 wheels for aarch64
- Installs cuDNN 9, cuDSS, cuSPARSELt, and CUDA 12.6 libraries for GPU inference
- Serves on port **9880** as `gpt-sovits-backend` systemd service
- Uses fine-tuned weights from `/opt/gpt-sovits/custom_weights`

### Fine-Tuning Pipeline (`run_sage_finetune.py`)

A five-stage training script that:

1. Extracts isolated vocal clips from `/opt/raphael-tts-dataset/isolated/` (UVR-MDX-NET separated stems)
2. Preprocesses audio via ffmpeg (highpass 80 Hz, 32 kHz mono PCM)
3. Extracts phonemes and BERT features using Chinese-RoBERTa and HuBERT pretrained models
4. Fine-tunes the SoVITS model (s2G/s2D) in FP32 on GPU 0
5. Fine-tunes the GPT stage and exports final weights to `/opt/gpt-sovits/custom_weights`

Deployed and executed by `finetune-gpt-sovits.yml`, which stops inference services first to free unified memory, runs training asynchronously (30-min timeout), then restarts services.

### Nightly Voice Optimizer (`autonomous_voice_optimizer.py`)

An autonomous retraining script deployed by `nightly-tts-train.yml`. It:

- Runs as a `oneshot` systemd service (`raphael-tts-nightly-train.service`)
- Triggered daily at **03:00 AM** by `raphael-tts-nightly-train.timer`
- Runs as user `maynard` with passwordless sudo for TTS service control only
- Sets full CUDA library paths for GPU access during training

---

## 3. How It's Deployed & Wired Together

### Playbook Execution Flow

| Playbook | Target | Role |
|----------|--------|------|
| `deploy_tts.yml` | `pi4-worker-01` | Legacy Piper server setup |
| `deploy-gpt-sovits.yml` | `orin-nano` | Full GPT-SoVITS engine install |
| `finetune-gpt-sovits.yml` | `orin-nano` | One-shot fine-tuning run |
| `nightly-tts-train.yml` | `orin-nano` | Nightly retraining timer |
| `deploy-orin-multimodal.yml` | `orin-nano` | Raphael TTS sidecar |

### Systemd Units on `orin-nano`

- **`raphael-tts`** — Raphael TTS sidecar (FastAPI, port 8880)
- **`gpt-sovits-backend`** — GPT-SoVITS inference server (port 9880)
- **`raphael-tts-nightly-train.service`** — oneshot retraining job
- **`raphael-tts-nightly-train.timer`** — daily 03:00 AM trigger

### Data Flow

1. **Training data** lives in `/opt/raphael-tts-dataset/isolated/` (vocal stems) and `/opt/raphael-tts-dataset/train_sage/` (processed wavs + logs)
2. **Fine-tuning** produces weights in `/opt/gpt-sovits/custom_weights/`
3. **Inference** services load from those weights; the sidecar loads `raphael.onnx` from `/opt/raphael-multimodal/tts/voices/`
4. **Memory management**: `finetune-gpt-sovits.yml` explicitly stops both inference services before training to reclaim Orin Nano's unified memory, then restarts them after completion (waits up to 120s for port 9880)

### Key Paths on `orin-nano`

- `/opt/gpt-sovits/` — engine repo, venv, pretrained models, custom weights
- `/opt/raphael-tts-dataset/` — training clips and experiment logs
- `/opt/raphael-multimodal/tts/` — sidecar voice models and config

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 05:33 AM EST.*
