# Voice & TTS Migration Playbooks

## Overview

The homelab's voice synthesis stack has evolved from a lightweight Piper-based TTS server on `worker-01` to a full GPT-SoVITS v2 fine-tuning pipeline with autonomous nightly retraining on the Orin Nano. This page documents what is installed, what each component does, and how everything is wired together.

---

## 1. What Is Installed & Configured

| Component | Node | Purpose |
|-----------|------|---------|
| Piper TTS (legacy) | `worker-01` | Lightweight ONNX "Amy" voice server |
| GPT-SoVITS v2 Engine | `orin-nano` | Neural TTS with fine-tuned weights, port **9880** |
| Raphael TTS Sidecar | `orin-nano` | Fast Piper-based sidecar, port **8880** |
| Nightly Voice Optimizer | `orin-nano` | Retraining at 03:00 AM via systemd timer |

> **Note:** The `z170n` (GTX 1080 Ti) node referenced in earlier revisions has been removed from the TTS pipeline. All GPU training now runs on `orin-nano`. The former `pi4-worker-01` hostname has been renamed to `worker-01` across inventory, telemetry, and playbooks.

---

## 2. What Each Service Does in Plain English

### Piper TTS Server (`/opt/piper/server.py` on `worker-01`)

A minimal Python HTTP server using `ThreadingHTTPServer` that loads the `en_US-amy-medium.onnx` voice model via `onnxruntime` and synthesizes speech from text requests. NumPy handles audio buffer manipulation. This is the original lightweight approach—fast and low-resource, but limited in voice quality. Deployed by `deploy_tts.yml`.

### Raphael TTS Sidecar (`orin-nano`)

A FastAPI application deployed via `deploy-orin-multimodal.yml` that serves the custom `raphael.onnx` voice model. It exposes:

- `GET /health` — returns status and whether the voice model is loaded
- `POST /v1/audio/speech` — accepts a `SpeechRequest` (input text, voice name, response format) and returns synthesized audio

The voice model is lazily loaded on first request from `/opt/raphael-multimodal/tts/voices/raphael.onnx`. Runs as systemd unit `raphael-tts`.

### GPT-SoVITS v2 Engine (`orin-nano`)

A full neural TTS inference backend deployed by `deploy-gpt-sovits.yml`. It clones the GPT-SoVITS repository, creates a Python venv with JetPack 6 CUDA 12.6 PyTorch/Torchaudio wheels, installs all dependencies (with torch force-locked to prevent pip from pulling incompatible versions), and runs the inference server on port **9880**. Systemd unit: `gpt-sovits-backend`.

### Fine-Tuning Pipeline (`run_sage_finetune.py`)

Deployed by `finetune-gpt-sovits.yml`, this script performs a 5-step GPT-SoVITS v2 fine-tune on verified "Great Sage" voice clips:

1. **Prep** — extracts isolated vocals via ffmpeg (highpass 80 Hz, 32 kHz mono PCM), builds `train.list`
2. **BERT/HuBERT feature extraction** — phoneme and BERT embeddings
3. **SoVITS fine-tune** — FP32 training on the Orin Nano GPU
4. **GPT fine-tune** — autoregressive model training
5. **Weight export** — copies final `.pth` weights to `/opt/gpt-sovits/custom_weights`

The playbook stops both `raphael-tts` and `gpt-sovits-backend` to free unified memory, runs training asynchronously (up to 1800 s), then restarts both services and waits for port 9880 to confirm readiness.

### Nightly Voice Optimizer (`autonomous_voice_optimizer.py`)

Deployed by `nightly-tts-train.yml`. A oneshot systemd service (`raphael-tts-nightly-train.service`) triggered daily at **03:00 AM** by `raphael-tts-nightly-train.timer`. It autonomously retrains the voice model using fresh data. A scoped sudoers rule (`/etc/sudoers.d/raphael-tts-train`) grants user `maynard` passwordless `systemctl start/stop/restart` for only the two TTS services—no broader privileges.

---

## 3. How It's Wired Together

### Deployment Playbooks

| Playbook | Target | Role |
|----------|--------|------|
| `deploy_tts.yml` | `worker-01` | Legacy Piper server |
| `deploy-gpt-sovits.yml` | `orin-nano` | GPT-SoVITS engine + deps |
| `deploy-orin-multimodal.yml` | `orin-nano` | Raphael TTS sidecar |
| `finetune-gpt-sovits.yml` | `orin-nano` | One-shot fine-tune run |
| `nightly-tts-train.yml` | `orin-nano` | Timer + optimizer script |

### Key Paths & Ports

- **`/opt/piper/`** — legacy Piper model and server on `worker-01`
- **`/opt/gpt-sovits/`** — repo, venv, pretrained models, custom weights on `orin-nano`
- **`/opt/raphael-multimodal/tts/voices/raphael.onnx`** — sidecar voice model
- **`/opt/raphael-tts-dataset/`** — isolated clips, training data, and fine-tune scripts
- **Port 9880** — GPT-SoVITS inference backend
- **Port 8880** — Raphael TTS sidecar (FastAPI)

### Data Flow

1. Voice clips are isolated (UVR-MDX-NET) into `/opt/raphael-tts-dataset/isolated/`
2. `run_sage_finetune.py` preprocesses clips → trains SoVITS + GPT → exports weights to `/opt/gpt-sovits/custom_weights/`
3. `gpt-sovits-backend` loads fine-tuned weights and serves on port 9880
4. `raphael-tts` sidecar provides a lightweight fallback on port 8880
5. Nightly timer retrains autonomously at 03:00, restarting services with updated weights

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 03:00 AM EST.*
