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

A neural text-to-speech engine cloned from the `RVC-Boss/GPT-SoVITS` repository into `/opt/gpt-sovits/repo`. It runs inside a dedicated Python venv at `/opt/gpt-sovits/venv` with JetPack 6 CUDA 12.6 PyTorch 2.8.0 wheels built for aarch64. The engine exposes an API on port **9880** and uses fine-tuned weights stored at `/opt/gpt-sovits/custom_weights`. Deployed by `deploy-gpt-sovits.yml`.

### Raphael TTS Sidecar (`orin-nano`)

A FastAPI-based sidecar that loads a Piper voice model (`raphael.onnx`) from `/opt/raphael-multimodal/tts/voices/`. It exposes:

- `GET /health` — returns voice-loaded status
- `POST /v1/audio/speech` — accepts `{input, voice, response_format}` and returns WAV audio

Deployed via `deploy-orin-multimodal.yml`. Runs on port **8880** as a lightweight fallback/companion to the heavier GPT-SoVITS engine.

### Fine-Tuning Pipeline (`run_sage_finetune.py`)

A five-stage training script that:

1. Extracts vocal-isolated clips from `/opt/raphael-tts-dataset/isolated/` (Great Sage character voice lines)
2. Preprocesses them via `ffmpeg` (highpass filter, 32 kHz mono PCM)
3. Runs GPT-SoVITS dataset preparation (phoneme extraction, BERT features)
4. Fine-tunes the SoVITS model (stage 1) and GPT model (stage 2) in FP32
5. Exports final weights to `/opt/gpt-sovits/custom_weights/`

Orchestrated by `finetune-gpt-sovits.yml`, which stops inference services during training to free unified memory, then restarts them afterward.

### Nightly Voice Optimizer (`autonomous_voice_optimizer.py`)

A systemd oneshot service triggered daily at **03:00 AM** by `raphael-tts-nightly-train.timer`. It autonomously retrains the voice model using fresh data, then restarts both `gpt-sovits-backend` and `raphael-tts` with updated weights. Deployed by `nightly-tts-train.yml`.

---

## 3. How It's Deployed & Wired Together

### Systemd Units on `orin-nano`

| Unit | Type | Trigger |
|------|------|---------|
| `gpt-sovits-backend` | service | Boot / manual |
| `raphael-tts` | service | Boot / manual |
| `raphael-tts-nightly-train.service` | oneshot | Timer at 03:00 |
| `raphael-tts-nightly-train.timer` | timer | Daily 03:00 |

The nightly optimizer runs as user `maynard` with a scoped sudoers rule (`/etc/sudoers.d/raphael-tts-train`) allowing passwordless `systemctl start/stop/restart` for only the two TTS services.

### Key Ports & Data Flow

- **Port 9880** — GPT-SoVITS v2 inference API (primary neural TTS)
- **Port 8880** — Raphael TTS sidecar (Piper-based, low-latency)
- Training reads from `/opt/raphael-tts-dataset/isolated/` (vocal-isolated WAVs)
- Training writes weights to `/opt/gpt-sovits/custom_weights/`
- Both inference services load weights from that directory at startup

### Playbook Execution Order

1. **`deploy-gpt-sovits.yml`** — Installs system deps, clones repo, creates venv with JetPack 6 CUDA 12.6 PyTorch wheels, locks cuDSS/cuSPARSELt runtime libs, verifies `torch.cuda.is_available()`
2. **`deploy-orin-multimodal.yml`** — Deploys the Raphael TTS sidecar (FastAPI + Piper voice)
3. **`finetune-gpt-sovits.yml`** — Stops inference, runs `run_sage_finetune.py` (async, 1800s timeout), restarts services, waits for port 9880
4. **`nightly-tts-train.yml`** — Deploys `autonomous_voice_optimizer.py`, installs systemd service + timer, enables 03:00 daily schedule
5. **`deploy_tts.yml`** — Legacy: deploys Piper server on `worker-01` (still active as fallback)

### Environment & Library Paths

All GPU work on `orin-nano` requires an explicit `LD_LIBRARY_PATH` covering:

- `/opt/gpt-sovits/venv/lib/python3.10/site-packages/nvidia/cudss/lib`
- `/opt/gpt-sovits/venv/lib/python3.10/site-packages/nvidia/cusparselt/lib`
- `/usr/local/cuda-12.6/targets/aarch64-linux/lib`
- `/usr/local/cuda-12.6/extras/CUPTI/lib64`
- `/usr/lib/aarch64-linux-gnu/nvidia`

This is set in both the fine-tuning playbook and the nightly systemd unit's `Environment=` directive.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 08:26 PM EST.*
