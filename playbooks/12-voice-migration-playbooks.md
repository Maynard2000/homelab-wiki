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

A scheduled script deployed to `orin-nano` that runs daily at **03:00 AM** via a systemd timer (`raphael-tts-nightly-train.timer`). It autonomously retrains and tunes voice quality without manual intervention. The older `nightly_tts_trainer.py` has been explicitly removed and replaced by this optimizer.

### Raphael Voice Migration (`agx-orin`)

A custom-trained `raphael.onnx` model deployed to `agx-orin`, served by a `raphael-tts` systemd service on **port 8880**. The migration playbook copies the model files, restarts the service, and verifies health via `http://localhost:8880/health` with retry logic (5 retries, 1-second delay).

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbook Map

| Playbook | Target Host | What It Does |
|----------|-------------|--------------|
| `deploy_tts.yml` | `pi4-worker-01` | Writes the Piper `server.py` with Amy ONNX model, sets system clock, restarts service |
| `deploy_raphael_tts_alpine.yml` | `pi4-worker-01` | Deploys native Alpine ONNX TTS + audio extractor; downloads voice model from HuggingFace (base64-encoded URLs to prevent terminal path stripping) |
| `migrate-raphael-voice.yml` | `agx-orin` | Copies `raphael.onnx` + `.json` to voices dir, restarts `raphael-tts` service, verifies health on port 8880 |
| `deploy-gpt-sovits.yml` | `orin-nano` | Full GPT-SoVITS install: clones repo, creates venv, installs JetPack 6 CUDA 12.6 PyTorch 2.8.0 aarch64 wheels, locks cuDSS/cuSPARSELt runtime libs |
| `finetune-gpt-sovits.yml` | `orin-nano` | Stops inference services to free unified memory, runs `run_sage_finetune.py`, restarts services, waits for port 9880 |
| `nightly-tts-train.yml` | `orin-nano` | Deploys `autonomous_voice_optimizer.py`, configures sudoers for passwordless systemctl control, installs systemd oneshot service + 03:00 AM timer |
| `deploy_raphael_train_z170n.yml` | `z170n` | Sets up Piper voice training pipeline with GTX 1080 Ti; downloads checkpoint from HuggingFace |

### Systemd Units on `orin-nano`

| Unit | Type | Role |
|------|------|------|
| `raphael-tts` | service | TTS inference endpoint (port 8880) |
| `gpt-sovits-backend` | service | GPT-SoVITS neural synthesis (port 9880) |
| `raphael-tts-nightly-train.service` | oneshot | Runs `autonomous_voice_optimizer.py` as user `maynard` |
| `raphael-tts-nightly-train.timer` | timer | Triggers nightly training at 03:00 daily |

### Key Data Flows

1. **Training data** originates from isolated vocal clips in `/opt/raphael-tts-dataset/isolated/` (UVR-MDX-NET separated vocals from Raphael dialogue).
2. **Preprocessing** resamples to 32 kHz mono PCM with 80 Hz highpass, writing to `/opt/raphael-tts-dataset/train_sage/wavs/`.
3. **Fine-tuning** uses pretrained GSV-v2final models (`s2G2333k.pth`, `s2D2333k.pth`, `s1bert25hz` checkpoint) with BERT and HuBERT feature extractors. Training runs FP32 on the Orin Nano GPU.
4. **Output weights** land in `/opt/gpt-sovits/custom_weights/` and are loaded by the backend services on restart.
5. **Memory management**: The fine-tuning playbook explicitly stops `raphael-tts` and `gpt-sovits-backend` before training to free the Orin Nano's unified memory, then restarts them afterward.

### Port Summary

| Port | Service | Node |
|------|---------|------|
| **8880** | `raphael-tts` (ONNX inference) | `agx-orin`, `pi4-worker-01` |
| **9880** | `gpt-sovits-backend` (neural TTS) | `orin-nano` |

### Sudoers & Security

The nightly optimizer requires passwordless `systemctl` access to only two services (`gpt-sovits-backend` and `raphael-tts`). This is scoped via `/etc/sudoers.d/raphael-tts-train` with validated syntax (`visudo -cf`), ensuring the training script can stop/start services for memory management without granting broad root access.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 21:20 UTC.*
