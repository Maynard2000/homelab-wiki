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

The voice model is lazily loaded on first request from `/opt/raphael-multimodal/tts/voices/raphael.onnx` with its companion JSON config. This provides a fast, low-latency fallback path for short utterances while the heavier GPT-SoVITS engine handles high-fidelity synthesis.

### GPT-SoVITS v2 Engine (`orin-nano`)

The full neural TTS pipeline cloned from `RVC-Boss/GPT-SoVITS` into `/opt/gpt-sovits/repo`. Deployed by `deploy-gpt-sovits.yml`, it installs:

- CUDA 12.6 libraries and cuDNN 9 for JetPack 6
- PyTorch 2.8.0 and Torchaudio 2.8.0 (aarch64 wheels from `nicolofranceschi/jetson-wheels`)
- All GPT-SoVITS Python dependencies (with torch/torchaudio force-locked to the Jetson-compatible builds)

The engine listens on port **9880** and serves as the primary high-quality voice backend.

### Fine-Tuning Pipeline (`run_sage_finetune.py`)

Deployed by `finetune-gpt-sovits.yml`, this script performs a complete GPT-SoVITS v2 fine-tune on eight curated "Great Sage" voice clips. The pipeline:

1. **Prepares audio** — extracts isolated vocals from `/opt/raphael-tts-dataset/isolated/`, applies highpass filtering at 80 Hz, resamples to 32 kHz mono PCM via ffmpeg
2. **Extracts phonemes & BERT features** — runs G2P and Chinese-RoBERTa feature extraction
3. **Trains SoVITS (Stage 2)** — FP32 training using pretrained `s2G2333k.pth` / `s2D2333k.pth` checkpoints
4. **Trains GPT (Stage 1)** — uses `s1bert25hz` pretrained checkpoint
5. **Exports weights** — saves final model to `/opt/gpt-sovits/custom_weights/`

The playbook stops `raphael-tts` and `gpt-sovits-backend` during training to free the Orin Nano's unified memory, then restarts both services and waits for port 9880 to confirm readiness.

### Nightly Voice Optimizer (`autonomous_voice_optimizer.py`)

Deployed by `nightly-tts-train.yml` as a systemd oneshot service (`raphael-tts-nightly-train.service`) triggered daily at **03:00 AM** via `raphael-tts-nightly-train.timer`. It autonomously retrains the voice model, managing service lifecycle through a scoped sudoers rule (`/etc/sudoers.d/raphael-tts-train`) that grants `maynard` passwordless control over only `gpt-sovits-backend` and `raphael-tts` start/stop/restart.

---

## 3. How It's Deployed & Wired Together

### Playbook Execution Flow

| Playbook | Target | Role |
|----------|--------|------|
| `deploy_tts.yml` | `pi4-worker-01` | Legacy Piper server |
| `deploy-gpt-sovits.yml` | `orin-nano` | Engine + CUDA stack |
| `deploy-orin-multimodal.yml` | `orin-nano` | Raphael sidecar |
| `finetune-gpt-sovits.yml` | `orin-nano` | One-shot fine-tune |
| `nightly-tts-train.yml` | `orin-nano` | Timer + optimizer |

### Key Ports & Paths

- **Port 9880** — GPT-SoVITS v2 inference backend (systemd: `gpt-sovits-backend`)
- **Port 8880** — Raphael TTS sidecar (systemd: `raphael-tts`)
- **`/opt/gpt-sovits/`** — repo, venv, pretrained models, custom weights
- **`/opt/raphael-tts-dataset/`** — isolated vocals, training clips, experiment logs
- **`/opt/raphael-multimodal/tts/voices/`** — ONNX voice model for the sidecar

### Data Flow

1. Audio source clips live in `/opt/raphael-tts-dataset/isolated/`
2. `run_sage_finetune.py` processes them into `/opt/raphael-tts-dataset/train_sage/wavs/`
3. Training outputs weights to `/opt/gpt-sovits/custom_weights/`
4. `gpt-sovits-backend` loads the latest weights on restart
5. `raphael-tts` sidecar serves the ONNX model for low-latency requests
6. The nightly timer repeats steps 2–5 autonomously at 03:00

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 11:45 AM EST.*
