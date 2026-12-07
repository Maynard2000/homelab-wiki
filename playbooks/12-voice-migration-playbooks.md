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

Deployed to `orin-nano` via the `nightly-tts-train.yml` playbook. Runs as a systemd oneshot service triggered by a daily timer at **03:00 AM**. It autonomously retrains the voice model, stops and restarts the `gpt-sovits-backend` and `raphael-tts` services via passwordless sudo (scoped to only those two units), and validates the result.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbook Map

| Playbook | Target Host | What It Does |
|----------|-------------|--------------|
| `deploy_tts.yml` | `pi4-worker-01` | Writes `/opt/piper/server.py` inline, sets system clock, restarts the TTS service |
| `deploy_raphael_tts_alpine.yml` | `pi4-worker-01` | Downloads ONNX model + JSON config from HuggingFace (base64-encoded URLs), sets up `/opt/raphael-tts` |
| `migrate-raphael-voice.yml` | `agx-orin` | Copies `raphael.onnx` + `.json` to the voices directory, restarts `raphael-tts` systemd unit, health-checks `localhost:8880/health` |
| `deploy-gpt-sovits.yml` | `orin-nano` | Installs CUDA 12.6 libs, clones GPT-SoVITS repo, creates venv with JetPack 6 aarch64 PyTorch 2.8.0 wheels, locks cuDSS/cuSPARSELt runtime |
| `finetune-gpt-sovits.yml` | `orin-nano` | Stops inference services, runs `run_sage_finetune.py` (async, 1800s timeout), restarts backend, waits for port 9880 |
| `nightly-tts-train.yml` | `orin-nano` | Deploys optimizer script, installs sudoers rule, creates `raphael-tts-nightly-train.service` (oneshot), enables 03:00 timer |
| `deploy_raphael_train_z170n.yml` | `z170n` | Sets up `/opt/raphael-train` with venv, downloads Piper checkpoint (epoch 1999, step 164000) from HuggingFace |

### Ports & Service Endpoints

| Service | Port | Node |
|---------|------|------|
| Raphael TTS (Piper/ONNX) | 8880 | `agx-orin` |
| GPT-SoVITS Backend | 9880 | `orin-nano` |

### Systemd Units on `orin-nano`

| Unit | Type | Role |
|------|------|------|
| `raphael-tts` | service | Lightweight ONNX inference endpoint |
| `gpt-sovits-backend` | service | Full neural TTS inference API |
| `raphael-tts-nightly-train` | oneshot | Runs `autonomous_voice_optimizer.py` |
| `raphael-tts-nightly-train.timer` | timer | Fires daily at 03:00 |

### Data Flow

```
Source dialogue recordings (8 clips)
  → Isolated vocals in /opt/raphael-tts-dataset/isolated/
    → Preprocessed WAVs (highpass 80Hz, 32kHz mono) in train_sage/wavs/
      → BERT + HuBERT feature extraction
        → SoVITS stage-2 fine-tuning (FP32, single GPU)
          → GPT prosody fine-tuning
            → Weights → /opt/gpt-sovits/custom_weights/
              → gpt-sovits-backend restart → serving on :9880
```

### Key Deployment Details

- **Memory management**: The `finetune-gpt-sovits.yml` playbook explicitly stops both `raphael-tts` and `gpt-sovits-backend` before training to free the Orin Nano's unified memory, then restarts them afterward.
- **CUDA library path**: All training and inference commands set `LD_LIBRARY_PATH` to include cuDSS, cuSPARSELt, CUDA 12.6 targets, and CUPTI paths—required for aarch64 JetPack 6 compatibility.
- **Sudoers scoping**: The nightly optimizer can only start/stop/restart the two TTS services—no broader sudo access.
- **Model provenance**: ONNX models are pulled from HuggingFace repos (`rhasppy/piper-voices`, `rhasppy/piper-checkpoints`) via base64-encoded URLs to prevent terminal path stripping during manual intervention.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 10:40 PM EST.*
