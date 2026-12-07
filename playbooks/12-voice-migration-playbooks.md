# Voice & TTS Migration Playbooks

## Overview

The homelab's voice synthesis stack has evolved through several iterations, migrating from a simple Piper-based TTS server to a full GPT-SoVITS fine-tuning pipeline with autonomous nightly training. This page documents what is installed, what each component does, and how everything is wired together across multiple nodes.

---

## 1. What Is Installed & Configured

| Component | Node(s) | Purpose |
|-----------|---------|---------|
| **Piper TTS (legacy)** | `pi4-worker-01` | Lightweight ONNX voice synthesis serving the "Amy" voice model |
| **Raphael TTS (Alpine ONNX)** | `pi4-worker-01` (default) | Native Alpine Linux ONNX inference + audio extraction |
| **Raphael Voice (custom ONNX)** | `agx-orin` | Custom-trained `raphael.onnx` model served via systemd on port **8880** |
| **GPT-SoVITS v2 Engine** | `orin-nano` | Full neural TTS engine with fine-tuned weights, inference on port **9880** |
| **Piper Voice Training Pipeline** | `z170n` (GTX 1080 Ti) | GPU-accelerated checkpoint training from HuggingFace base |
| **Autonomous Nightly Optimizer** | `orin-nano` | Scheduled retraining and quality tuning at 03:00 AM daily |

---

## 2. What Each Service Does in Plain English

### Piper TTS Server (`/opt/piper/server.py`)

A minimal Python HTTP server using `ThreadingHTTPServer` that loads an ONNX voice model (`en_US-amy-medium.onnx`) via `onnxruntime` and synthesizes speech from text requests. It uses NumPy for audio buffer manipulation. This is the original lightweight approach—fast, low-resource, but limited in voice quality and expressiveness.

### Raphael TTS Alpine Deployment (`/opt/raphael-tts/`)

Deployed via `deploy_raphael_tts_alpine.yml`, this playbook installs a native Alpine Linux ONNX inference stack on worker nodes. It pulls the `en_US-amy-medium` ONNX model and its JSON config from HuggingFace (URLs base64-encoded to prevent clipboard/terminal path stripping), along with a YouTube audio source for reference extraction. The service runs under user `maynard` in `/opt/raphael-tts/`.

### Raphael Voice on AGX Orin (`agx-orin`)

The `migrate-raphael-voice.yml` playbook copies a custom-trained `raphael.onnx` model and its companion JSON config into the voices directory on `agx-orin`. After copying, it restarts the `raphael-tts` systemd service and then polls `http://localhost:8880/health` (up to 5 retries, 1-second delay) to confirm the service is healthy and serving the correct voice.

### GPT-SoVITS Engine (`/opt/gpt-sovits/`)

A full neural text-to-speech system built on the GPT-SoVITS v2 architecture. The `deploy-gpt-sovits.yml` playbook:

1. Installs system libraries (CUDA 12.6, cuDNN 9, FFmpeg, SoX, OpenBLAS, cmake, build-essential)
2. Clones the GPT-SoVITS repository from `RVC-Boss/GPT-SoVITS` (main branch, shallow)
3. Creates a Python venv and installs **JetPack 6 CUDA 12.6 PyTorch 2.8.0** and **Torchaudio 2.8.0** wheels compiled for aarch64 (from `nicolofranceschi/jetson-wheels`)
4. Installs GPT-SoVITS Python dependencies while force-locking the JetPack torch/torchaudio versions to prevent pip from pulling incompatible x86 wheels
5. Force-locks `nvidia-cudss-cu12` and `nvidia-cusparselt-cu12` runtime libraries, then verifies CUDA availability

The engine uses BERT (Chinese RoBERTa WWM Ext Large) for text encoding, HuBERT (Chinese HuBERT Base) for audio features, SoVITS for voice cloning, and GPT for prosody/timing. It exposes inference on **port 9880**.

### Fine-Tuning Pipeline (`run_sage_finetune.py`)

A five-step training script that:

1. Extracts isolated vocal clips from Raphael dialogue recordings (8 specific clips, e.g., "Attainment of both heat resistance and cold resistance…")
2. Preprocesses audio via FFmpeg: highpass filter at 80 Hz, resample to 32 kHz mono PCM s16le
3. Runs phoneme/BERT feature extraction using pretrained models
4. Fine-tunes the SoVITS model (stage 2) in FP32
5. Fine-tunes the GPT model

Output weights land in `/opt/gpt-sovits/custom_weights/`. The `finetune-gpt-sovits.yml` playbook orchestrates this by first **stopping** `raphael-tts` and `gpt-sovits-backend` to free the Orin Nano's unified memory, running the training script (async, 1800s timeout, 15s poll), then restarting both services and waiting for port 9880 to open (120s timeout).

### Piper Voice Training on z170n

The `deploy_raphael_train_z170n.yml` playbook sets up a training environment on `z170n` (GTX 1080 Ti) at `/opt/raphael-train/` with its own venv. It downloads a Piper checkpoint from HuggingFace (`rhasspy/piper-checkpoints`, epoch 1999, step 164000) via a base64-encoded URL and a raw dataset zip from `/tmp/raw_dataset.zip`.

### Autonomous Nightly Optimizer (`autonomous_voice_optimizer.py`)

Deployed to `orin-nano` via `nightly-tts-train.yml`. The playbook:

1. Removes the deprecated `nightly_tts_trainer.py`
2. Copies `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`
3. Grants `maynard` passwordless sudo for **only** `gpt-sovits-backend` and `raphael-tts` systemctl start/stop/restart (via `/etc/sudoers.d/raphael-tts-train`)
4. Installs a `Type=oneshot` systemd service (`raphael-tts-nightly-train.service`) with the full CUDA `LD_LIBRARY_PATH` set
5. Enables a **03:00 AM daily timer** (`raphael-tts-nightly-train.timer`)

---

## 3. How It's Wired Together

### Ports & Endpoints

| Service | Node | Port | Health Check |
|---------|------|------|-------------|
| Raphael TTS (AGX Orin) | `agx-orin` | **8880** | `GET /health` |
| GPT-SoVITS Backend | `orin-nano` | **9880** | TCP port open |

### Systemd Units

| Unit | Node | Type | Trigger |
|------|------|------|---------|
| `raphael-tts` | `agx-orin`, `orin-nano` | service | Manual / playbook restart |
| `gpt-sovits-backend` | `orin-nano` | service | Manual / playbook restart |
| `raphael-tts-nightly-train.service` | `orin-nano` | oneshot | Timer at 03:00 daily |
| `raphael-tts-nightly-train.timer` | `orin-nano` | timer | Persistent, enabled |

### Data Flow

```
Raphael dialogue recordings
  → Isolated vocals (UVR-MDX-NET) → /opt/raphael-tts-dataset/isolated/
    → FFmpeg preprocess (80Hz HP, 32kHz mono) → train_sage/wavs/
      → BERT + HuBERT feature extraction
        → SoVITS stage-2 fine-tune (FP32)
          → GPT fine-tune
            → /opt/gpt-sovits/custom_weights/
              → gpt-sovits-backend restart (port 9880)
```

### Playbook Dependency Chain

1. **`deploy-gpt-sovits.yml`** — base engine install on `orin-nano`
2. **`finetune-gpt-sovits.yml`** — one-shot fine-tune using `run_sage_finetune.py`
3. **`nightly-tts-train.yml`** — installs the autonomous optimizer + timer for ongoing quality improvement
4. **`deploy_raphael_tts_alpine.yml`** — lightweight ONNX fallback on worker nodes
5. **`migrate-raphael-voice.yml`** — custom voice model deployment to `agx-orin`
6. **`deploy_raphael_train_z170n.yml`** — GPU training pipeline on `z170n`

The nightly optimizer runs autonomously: it stops inference services, retrains with fresh data, restarts services, and verifies health—all without human intervention, enabled by the scoped sudoers rule.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 01:03 AM EST.*
