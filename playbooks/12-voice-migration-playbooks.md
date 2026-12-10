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

### GPT-SoVITS v2 Engine (`orin-nano`)

A neural text-to-speech engine cloned from the `RVC-Boss/GPT-SoVITS` repository into `/opt/gpt-sovits/repo`. It runs inside a dedicated Python venv at `/opt/gpt-sovits/venv` with JetPack 6 CUDA 12.6 PyTorch 2.8.0 wheels built for aarch64. The engine listens on **port 9880** and is managed by the `gpt-sovits-backend` systemd unit. Deployed by `deploy-gpt-sovits.yml`.

Key deployment details:
- System packages installed: `git`, `git-lfs`, `cmake`, `build-essential`, `ffmpeg`, `sox`, CUDA 12.6 libraries, and cuDNN 9.
- PyTorch and Torchaudio are force-locked to JetPack 6 aarch64 wheels to prevent pip from pulling incompatible x86 builds.
- A `.jp6_cudss0_locked` sentinel file confirms successful CUDA availability verification.

### Raphael TTS Sidecar (`orin-nano`)

A FastAPI application deployed via `deploy-orin-multimodal.yml` that serves the custom `raphael.onnx` voice model. It exposes:

- `GET /health` — returns status and whether the voice model is loaded
- `POST /v1/audio/speech` — accepts a `SpeechRequest` (fields: `input`, `voice`, `response_format`) and returns synthesized audio

The voice model lives at `/opt/raphael-multimodal/tts/voices/raphael.onnx` with its config at the matching `.json` path. It is loaded lazily on first request via `PiperVoice.load()`. Managed by the `raphael-tts` systemd unit.

### Fine-Tuning Pipeline (`run_sage_finetune.py`)

A five-stage Python script that fine-tunes GPT-SoVITS v2 on eight curated "Great Sage" voice clips. The pipeline:

1. **Prepares** isolated vocal WAVs from `/opt/raphael-tts-dataset/isolated/`, resampling to 32 kHz mono PCM with an 80 Hz highpass filter.
2. **Extracts** phonemes and BERT features using Chinese RoBERTa and HuBERT pretrained models.
3. **Trains** the SoVITS (s2) model in FP32 using pretrained `s2G2333k.pth` and `s2D2333k.pth` weights.
4. **Trains** the GPT (s1) model using the `s1bert25hz` checkpoint.
5. **Copies** final weights to `/opt/gpt-sovits/custom_weights/`.

Deployed and executed by `finetune-gpt-sovits.yml`, which stops both inference services to free the Orin Nano's unified memory, runs training asynchronously (up to 1800 s), then restarts both services and waits for port 9880 to come back up.

### Nightly Voice Optimizer (`autonomous_voice_optimizer.py`)

An autonomous retraining script deployed by `nightly-tts-train.yml`. It runs as a oneshot systemd service (`raphael-tts-nightly-train.service`) triggered daily at **03:00 AM** by `raphael-tts-nightly-train.timer`. The script has passwordless sudo access to start/stop/restart only the `gpt-sovits-backend` and `raphael-tts` services (scoped via `/etc/sudoers.d/raphael-tts-train`).

---

## 3. How It Is Deployed & Wired Together

### Playbook → Service Mapping

| Playbook | Target | What It Does |
|----------|--------|--------------|
| `deploy_tts.yml` | `worker-01` | Writes `/opt/piper/server.py`, restarts Piper |
| `deploy-gpt-sovits.yml` | `orin-nano` | Clones repo, builds venv, installs CUDA deps |
| `deploy-orin-multimodal.yml` | `orin-nano` | Deploys FastAPI sidecar + voice model |
| `finetune-gpt-sovits.yml` | `orin-nano` | Stops services, runs training, restarts |
| `nightly-tts-train.yml` | `orin-nano` | Installs optimizer script + 03:00 timer |

### Systemd Units on `orin-nano`

- **`gpt-sovits-backend`** — GPT-SoVITS inference server on port 9880
- **`raphael-tts`** — FastAPI Piper sidecar on port 8880
- **`raphael-tts-nightly-train.service`** — oneshot retraining job
- **`raphael-tts-nightly-train.timer`** — daily 03:00 AM trigger

### Data Flow

```
Text Request
  → Raphael TTS Sidecar (:8880) → Piper ONNX → WAV response (fast path)
  → GPT-SoVITS Backend (:9880) → Neural TTS → WAV response (high quality)

Nightly (03:00):
  autonomous_voice_optimizer.py
    → stops inference services
    → runs fine-tuning on updated clips
    → copies new weights to /opt/gpt-sovits/custom_weights/
    → restarts services with improved model
```

### Key Paths on `orin-nano`

- `/opt/gpt-sovits/` — engine repo, venv, pretrained models, custom weights
- `/opt/raphael-tts-dataset/` — isolated clips, training data, fine-tune script
- `/opt/raphael-multimodal/tts/voices/` — `raphael.onnx` sidecar model

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 02:14 PM EST.*
