# Voice & TTS Migration Playbooks

## Overview

The homelab's voice synthesis stack has evolved through several iterations, migrating from a simple Piper-based TTS server to a full GPT-SoVITS fine-tuning pipeline with autonomous nightly training. This page documents what is installed, what each component does, and how everything is wired together across multiple nodes.

---

## 1. What Is Installed & Configured

| Component | Node(s) | Purpose |
|-----------|---------|---------|
| **Piper TTS (legacy)** | `pi4-worker-01` | Lightweight ONNX voice synthesis serving the "Amy" voice model |
| **Raphael TTS (Alpine ONNX)** | `pi4-worker-01` (default) | Native Alpine Linux ONNX inference + audio extraction |
| **Raphael Voice (custom ONNX)** | `agx-orin` | Custom-trained `raphael.onnx` model served via systemd |
| **GPT-SoVITS v2 Engine** | `orin-nano` | Full neural TTS engine with fine-tuned weights |
| **Piper Voice Training Pipeline** | `z170n` (GTX 1080 Ti) | GPU-accelerated checkpoint training |
| **Autonomous Nightly Optimizer** | `orin-nano` | Scheduled retraining and quality tuning |

---

## 2. What Each Service Does in Plain English

### Piper TTS Server (`/opt/piper/server.py`)

A minimal Python HTTP server using `ThreadingHTTPServer` that loads an ONNX voice model (`en_US-amy-medium.onnx`) via `onnxruntime` and synthesizes speech from text requests. It uses NumPy for audio buffer manipulation. This is the original lightweight approach—fast, low-resource, but limited in voice quality and expressiveness.

### GPT-SoVITS Engine (`/opt/gpt-sovits/`)

A full neural text-to-speech system built on the GPT-SoVITS v2 architecture. It uses:
- **BERT** (Chinese RoBERTa WWM Ext Large) for phoneme/text encoding
- **HuBERT** (Chinese HuBERT Base) for audio feature extraction
- **SoVITS** model for voice cloning and synthesis
- **GPT** model for prosody and timing prediction

The engine runs on `orin-nano` with JetPack 6 CUDA 12.6 PyTorch wheels compiled for aarch64. It exposes an inference API on **port 9880**.

### Fine-Tuning Pipeline (`run_sage_finetune.py`)

A five-step training script that:
1. Extracts isolated vocal clips from Raphael dialogue recordings (8 specific clips)
2. Preprocesses audio (highpass filter at 80 Hz, resample to 32 kHz mono PCM)
3. Runs phoneme/BERT feature extraction
4. Fine-tunes the SoVITS model (stage 2)
5. Fine-tunes the GPT model

Output weights land in `/opt/gpt-sovits/custom_weights/`.

### Autonomous Nightly Optimizer (`autonomous_voice_optimizer.py`)

A scheduled script deployed to `orin-nano` that runs daily at **03:00 AM** via a systemd timer (`raphael-tts-nightly-train.timer`). It autonomously retrains and tunes voice quality. The older `nightly_tts_trainer.py` has been explicitly removed and replaced by this optimizer.

### Raphael Voice Migration (`agx-orin`)

A custom-trained `raphael.onnx` model deployed to `agx-orin`, served via the `raphael-tts` systemd service on **port 8880**. The migration playbook copies the ONNX model and its JSON config, restarts the service, and verifies health via `http://localhost:8880/health`.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbook Map

| Playbook | Target Host | What It Does |
|----------|-------------|--------------|
| `deploy_tts.yml` | `pi4-worker-01` | Writes `/opt/piper/server.py` inline, sets system clock, restarts TTS |
| `deploy_raphael_tts_alpine.yml` | `pi4-worker-01` | Downloads ONNX model + JSON from HuggingFace (base64-encoded URLs), sets up `/opt/raphael-tts` |
| `deploy_raphael_train_z170n.yml` | `z170n` | Creates venv at `/opt/raphael-train/.venv`, downloads Piper checkpoint (epoch 1999, step 164000) |
| `deploy-gpt-sovits.yml` | `orin-nano` | Installs system libs (CUDA 12.6, cuDNN 9, ffmpeg, sox), clones GPT-SoVITS repo, creates venv with JetPack 6 PyTorch 2.8.0 aarch64 wheels, force-locks cuDSS/cuSPARSELt |
| `finetune-gpt-sovits.yml` | `orin-nano` | Stops inference services, runs `run_sage_finetune.py` (async, 1800s timeout), restarts services, waits for port 9880 |
| `nightly-tts-train.yml` | `orin-nano` | Deploys optimizer script, configures sudoers for passwordless systemctl, installs systemd oneshot service + 03:00 timer |
| `migrate-raphael-voice.yml` | `agx-orin` | Copies `raphael.onnx` + JSON, restarts `raphael-tts`, verifies health endpoint |

### Systemd Units on `orin-nano`

| Unit | Type | Purpose |
|------|------|---------|
| `raphael-tts` | service | Primary TTS inference endpoint |
| `gpt-sovits-backend` | service | GPT-SoVITS neural engine on port 9880 |
| `raphael-tts-nightly-train.service` | oneshot | Runs `autonomous_voice_optimizer.py` |
| `raphael-tts-nightly-train.timer` | timer | Triggers nightly training at 03:00 daily |

### Key Ports & Endpoints

| Port | Node | Service |
|------|------|---------|
| **8880** | `agx-orin` | Raphael TTS (custom ONNX voice) |
| **9880** | `orin-nano` | GPT-SoVITS inference backend |

### Data Flow

1. **Training data** lives at `/opt/raphael-tts-dataset/` on `orin-nano`—isolated vocal clips in `/isolated/`, preprocessed WAVs in `/train_sage/wavs/`.
2. **Fine-tuning** produces weights in `/opt/gpt-sovits/custom_weights/`, which the backend loads on restart.
3. **Nightly optimizer** stops inference services to free Orin Nano's unified memory, retrains, then restarts them—ensuring zero memory contention.
4. **Sudoers** (`/etc/sudoers.d/raphael-tts-train`) grants `maynard` passwordless control over only the two TTS services, enabling the optimizer to manage service lifecycle autonomously.
5. **LD_LIBRARY_PATH** is explicitly set in both the systemd unit and finetune playbook to include cuDSS, cuSPARSELt, CUDA 12.6, and NVIDIA runtime paths—critical for aarch64 JetPack 6 compatibility.

### Deployment Gotchas

- The `deploy-gpt-sovits.yml` playbook force-reinstalls PyTorch/torchaudio **three times** to prevent pip dependency resolution from pulling incompatible x86 wheels over the JetPack 6 aarch64 builds.
- HuggingFace model URLs are base64-encoded in playbooks to prevent terminal/clipboard path stripping during manual execution.
- The `finetune-gpt-sovits.yml` runs async with a 1800-second timeout and 15-second poll interval, reflecting the multi-stage GPU training duration on constrained hardware.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 23:17 UTC.*
