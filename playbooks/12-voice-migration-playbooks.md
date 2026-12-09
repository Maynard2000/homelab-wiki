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

A neural text-to-speech engine cloned from the `RVC-Boss/GPT-SoVITS` repository into `/opt/gpt-sovits/repo`. It runs inside a dedicated Python venv (`/opt/gpt-sovits/venv`) with JetPack 6 CUDA 12.6 PyTorch 2.8.0 wheels built for aarch64. The backend listens on port **9880** and is managed by the `gpt-sovits-backend` systemd service.

### Fine-Tuning Pipeline (`run_sage_finetune.py`)

A five-stage training script that:

1. Extracts isolated vocal clips from `/opt/raphael-tts-dataset/isolated/` (UVR-processed stems)
2. Normalizes them via `ffmpeg` (highpass 80 Hz, 32 kHz mono PCM)
3. Runs GPT-SoVITS dataset preparation (phoneme extraction, BERT features, HuBERT)
4. Fine-tunes the SoVITS model (stage 2) in FP32
5. Fine-tunes the GPT model (stage 1) and exports custom weights to `/opt/gpt-sovits/custom_weights/`

Deployed and executed by `finetune-gpt-sovits.yml`, which stops inference services first to free the Orin Nano's unified memory, runs training asynchronously (30-minute timeout), then restarts both services and waits for port 9880 to open.

### Nightly Voice Optimizer (`autonomous_voice_optimizer.py`)

Deployed by `nightly-tts-train.yml` to `/opt/raphael-tts-dataset/train_sage/`. Runs as a `oneshot` systemd service (`raphael-tts-nightly-train.service`) triggered daily at **03:00 AM** by `raphael-tts-nightly-train.timer`. The script can autonomously stop/start/restart both TTS services via a scoped sudoers rule (`/etc/sudoers.d/raphael-tts-train`) that grants `maynard` passwordless control over only `gpt-sovits-backend` and `raphael-tts` systemctl actions.

---

## 3. How It Is Deployed & Wired Together

### Playbook Execution Order

| Playbook | Target | Role |
|----------|--------|------|
| `deploy_tts.yml` | `pi4-worker-01` | Legacy Piper server |
| `deploy-orin-multimodal.yml` | `orin-nano` | Raphael TTS sidecar |
| `deploy-gpt-sovits.yml` | `orin-nano` | GPT-SoVITS engine + venv |
| `finetune-gpt-sovits.yml` | `orin-nano` | One-shot fine-tuning run |
| `nightly-tts-train.yml` | `orin-nano` | Timer + optimizer script |

### Key Ports & Services on `orin-nano`

- **Port 9880** — GPT-SoVITS backend (neural TTS inference)
- **Port 8880** — Raphael TTS sidecar (fast Piper-based fallback)
- **`gpt-sovits-backend`** — systemd service for the neural engine
- **`raphael-tts`** — systemd service for the FastAPI sidecar
- **`raphael-tts-nightly-train.timer`** — triggers retraining at 03:00 AM daily

### Data Flow

1. **Training data** lives in `/opt/raphael-tts-dataset/isolated/` (UVR-isolated vocal stems)
2. **Prepared clips** are written to `/opt/raphael-tts-dataset/train_sage/wavs/`
3. **Fine-tuned weights** export to `/opt/gpt-sovits/custom_weights/`
4. **Inference** loads weights from the custom_weights directory at service start
5. The sidecar's `raphael.onnx` model sits at `/opt/raphael-multimodal/tts/voices/raphael.onnx`

### CUDA & Library Paths

All GPT-SoVITS operations require an explicit `LD_LIBRARY_PATH` covering:

- cuDSS and cuSPARSELt libs from the venv's `site-packages/nvidia/`
- CUDA 12.6 runtime (`/usr/local/cuda-12.6/targets/aarch64-linux/lib`)
- CUPTI profiling libs
- System NVIDIA aarch64 drivers

This path is baked into both the systemd service environment and the Ansible shell tasks to ensure `torch.cuda.is_available()` returns true on the Orin Nano's integrated GPU.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 02:51 PM EST.*
