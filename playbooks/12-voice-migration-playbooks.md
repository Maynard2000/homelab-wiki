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

The voice model is lazily loaded on first request from `/opt/raphael-multimodal/tts/voices/raphael.onnx` with its companion JSON config. The `SpeechRequest` model defaults to voice `"raphael"` and response format `"wav"`.

### GPT-SoVITS v2 Engine (`orin-nano`)

A full neural TTS inference backend deployed by `deploy-gpt-sovits.yml`. It clones the upstream `RVC-Boss/GPT-SoVITS` repo into `/opt/gpt-sovits/repo`, creates a dedicated Python 3.10 venv at `/opt/gpt-sovits/venv`, and installs JetPack 6 CUDA 12.6 PyTorch 2.8.0 + Torchaudio wheels (aarch64). The playbook also force-locks `nvidia-cudss-cu12` and `nvidia-cusparselt-cu12` runtime libraries and verifies CUDA availability at deploy time. The backend listens on port **9880**.

### Fine-Tuning Pipeline (`run_sage_finetune.py`)

Deployed by `finetune-gpt-sovits.yml`, this script runs a five-step GPT-SoVITS v2 fine-tuning process on eight curated "Great Sage" voice clips:

1. **Dataset prep** — isolates vocal stems from `/opt/raphael-tts-dataset/isolated/`, applies highpass filtering at 80 Hz, resamples to 32 kHz mono PCM via `ffmpeg`, and writes a `train.list` manifest.
2. **Phoneme & BERT feature extraction** — uses Chinese RoBERTa WWM Ext Large and Chinese HuBERT Base pretrained models.
3. **SoVITS (s2) fine-tuning** — starts from `s2G2333k.pth` / `s2D2333k.pth` pretrained weights in FP32 mode.
4. **GPT (s1) fine-tuning** — starts from `s1bert25hz-5kh-longer` checkpoint.
5. **Weight export** — copies final weights to `/opt/gpt-sovits/custom_weights/`.

The playbook stops both `raphael-tts` and `gpt-sovits-backend` services before training to free the Orin Nano's unified memory, runs the pipeline asynchronously (up to 1800 s), then restarts both services and waits for port 9880 to open.

### Nightly Voice Optimizer (`autonomous_voice_optimizer.py`)

Deployed by `nightly-tts-train.yml`. This script replaces the deprecated `nightly_tts_trainer.py` (which is explicitly removed). It runs as a `oneshot` systemd service (`raphael-tts-nightly-train.service`) triggered daily at **03:00 AM** by `raphael-tts-nightly-train.timer`. The service runs as user `maynard` with a scoped sudoers rule (`/etc/sudoers.d/raphael-tts-train`) allowing passwordless `systemctl start/stop/restart` for only `gpt-sovits-backend` and `raphael-tts`.

---

## 3. How It's Deployed & Wired Together

### Playbook Execution Order

| Playbook | Target | Role |
|----------|--------|------|
| `deploy_tts.yml` | `pi4-worker-01` | Legacy Piper server |
| `deploy-gpt-sovits.yml` | `orin-nano` | GPT-SoVITS engine + venv |
| `deploy-orin-multimodal.yml` | `orin-nano` | Raphael TTS sidecar |
| `finetune-gpt-sovits.yml` | `orin-nano` | One-shot fine-tuning run |
| `nightly-tts-train.yml` | `orin-nano` | Timer + optimizer service |

### Key Ports & Paths

- **Port 9880** — GPT-SoVITS inference backend (systemd: `gpt-sovits-backend`)
- **Port 8880** — Raphael TTS sidecar (systemd: `raphael-tts`)
- **`/opt/gpt-sovits/`** — repo, venv, pretrained models, custom weights
- **`/opt/raphael-tts-dataset/`** — isolated stems, training data, experiment logs
- **`/opt/raphael-multimodal/tts/voices/`** — `raphael.onnx` + config for the sidecar

### Data Flow

1. Text arrives at the sidecar (`:8880`) or backend (`:9880`).
2. The sidecar synthesizes via `PiperVoice` using `raphael.onnx` (fast, lightweight).
3. The backend uses fine-tuned GPT-SoVITS v2 weights for higher-quality neural speech.
4. Every night at 03:00, the optimizer may re-run fine-tuning with updated clips, stopping inference services, training, then restarting them automatically.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 09:46 PM EST.*
