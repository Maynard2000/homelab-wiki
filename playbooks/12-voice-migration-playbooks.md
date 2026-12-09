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

A neural text-to-speech engine cloned from the `RVC-Boss/GPT-SoVITS` repository into `/opt/gpt-sovits/repo`. It runs inside a dedicated Python venv (`/opt/gpt-sovits/venv`) with JetPack 6 CUDA 12.6 PyTorch 2.8.0 wheels compiled for aarch64. The backend listens on port **9880** and is managed by the `gpt-sovits-backend` systemd service.

### Fine-Tuning Pipeline (`run_sage_finetune.py`)

A five-stage training script that:

1. Extracts isolated vocal clips from `/opt/raphael-tts-dataset/isolated/` (UVR-MDX-NET separated stems)
2. Preprocesses them to 32 kHz mono WAV via `ffmpeg`
3. Runs phoneme/BERT feature extraction using Chinese-RoBERTa and HuBERT models
4. Fine-tunes the SoVITS (s2) and GPT (s1) model stages in FP32
5. Exports final weights to `/opt/gpt-sovits/custom_weights/`

Deployed and executed by `finetune-gpt-sovits.yml`, which stops both inference services during training to free unified memory, then restarts them afterward.

### Autonomous Nightly Voice Optimizer (`orin-nano`)

A `oneshot` systemd service (`raphael-tts-nightly-train.service`) triggered daily at **03:00 AM** by `raphael-tts-nightly-train.timer`. It runs `autonomous_voice_optimizer.py` which can independently manage the training cycle—stopping services, retraining, and restarting—using passwordless `sudo` rules scoped to only the `gpt-sovits-backend` and `raphael-tts` units.

---

## 3. How It Is Deployed & Wired Together

### Playbook Execution Order

| Playbook | Target | Role |
|----------|--------|------|
| `deploy_tts.yml` | `pi4-worker-01` | Legacy Piper deploy |
| `deploy-gpt-sovits.yml` | `orin-nano` | Engine install + venv |
| `deploy-orin-multimodal.yml` | `orin-nano` | Sidecar + voice assets |
| `finetune-gpt-sovits.yml` | `orin-nano` | One-shot training run |
| `nightly-tts-train.yml` | `orin-nano` | Timer + optimizer |

### Key Ports & Services

- **Port 9880** — GPT-SoVITS backend inference API (systemd: `gpt-sovits-backend`)
- **Port 8880** — Raphael TTS Sidecar FastAPI (systemd: `raphael-tts`)

### Data Flow

1. Audio source clips live in `/opt/raphael-tts-dataset/isolated/`
2. `run_sage_finetune.py` preprocesses → trains → writes weights to `/opt/gpt-sovits/custom_weights/`
3. `gpt-sovits-backend` loads the latest weights at startup
4. `raphael-tts` sidecar serves low-latency Piper inference as a fallback or fast path
5. The nightly timer re-runs optimization autonomously at 03:00

### Memory Management

The `finetune-gpt-sovits.yml` playbook explicitly stops both `raphael-tts` and `gpt-sovits-backend` before training begins, then restarts them and waits up to 120 seconds for port 9880 to become available—ensuring the Orin Nano's unified memory is fully available for FP32 training without OOM conflicts.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 08:39 AM EST.*
