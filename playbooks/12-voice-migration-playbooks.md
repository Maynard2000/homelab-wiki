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

Deployed to `orin-nano` via the `nightly-tts-train.yml` playbook. Runs as a systemd oneshot service triggered by a daily timer at **03:00 AM**. It has passwordless sudo access to start/stop/restart only `gpt-sovits-backend` and `raphael-tts`—nothing else—keeping the blast radius tight.

---

## 3. How It Is Deployed & Wired Together

### Playbook Inventory

| Playbook | Target Host | What It Does |
|----------|-------------|--------------|
| `deploy_tts.yml` | `pi4-worker-01` | Writes `/opt/piper/server.py` inline, sets system clock, restarts service |
| `deploy_raphael_tts_alpine.yml` | `pi4-worker-01` | Downloads ONNX model + JSON config from HuggingFace (base64-encoded URLs), installs audio extractor tooling |
| `migrate-raphael-voice.yml` | `agx-orin` | Copies `raphael.onnx` + `raphael.onnx.json` to voices dir, restarts `raphael-tts` systemd unit, health-checks `localhost:8880/health` |
| `deploy-gpt-sovits.yml` | `orin-nano` | Installs system libs (CUDA 12.6, cuDNN 9, ffmpeg, sox), clones GPT-SoVITS repo, creates venv with JetPack 6 aarch64 PyTorch 2.8.0 wheels, force-locks cuDSS/cuSPARSELt runtime libs |
| `finetune-gpt-sovits.yml` | `orin-nano` | Stops inference services to free unified memory, runs `run_sage_finetune.py` (async, 1800s timeout), restarts backend + TTS, waits for port 9880 |
| `nightly-tts-train.yml` | `orin-nano` | Deploys optimizer script, configures sudoers, installs systemd oneshot service + timer at 03:00 daily |
| `deploy_raphael_train_z170n.yml` | `z170n` | Sets up Piper checkpoint training environment with venv at `/opt/raphael-train/.venv`, downloads epoch-1999 checkpoint from HuggingFace |

### Key Ports & Endpoints

| Service | Port | Node |
|---------|------|------|
| GPT-SoVITS inference API | **9880** | `orin-nano` |
| Raphael TTS health endpoint | **8880** | `agx-orin` |

### Systemd Units on `orin-nano`

| Unit | Type | Role |
|------|------|------|
| `raphael-tts` | service | Inference server serving synthesized voice |
| `gpt-sovits-backend` | service | GPT-SoVITS neural engine backend |
| `raphael-tts-nightly-train.service` | oneshot | Runs `autonomous_voice_optimizer.py` |
| `raphael-tts-nightly-train.timer` | timer | Triggers nightly training at 03:00 |

### Data Flow

```
Source dialogue recordings (8 clips)
  → Isolated vocals via UVR-MDX-NET-Inst_HQ_3
  → ffmpeg preprocessing (highpass 80Hz, 32kHz mono PCM)
  → BERT/HuBERT feature extraction
  → SoVITS stage-2 fine-tune (FP32, single GPU)
  → GPT prosody fine-tune
  → Weights → /opt/gpt-sovits/custom_weights/
  → gpt-sovits-backend restart → port 9880 live
```

### Memory Management on Orin Nano

The Orin Nano uses unified memory shared between CPU and GPU. The `finetune-gpt-sovits.yml` playbook explicitly **stops both `raphael-tts` and `gpt-sovits-backend`** before training begins, then restarts them after—preventing OOM during the FP32 fine-tuning pass. The async execution with a 1800-second timeout and 15-second poll interval keeps Ansible from blocking indefinitely.

### Dependency Locking

The GPT-SoVITS deployment uses a multi-pass force-reinstall strategy: install JetPack 6 wheels first, install requirements (excluding torch/torchaudio), then force-reinstall the JetPack wheels again to prevent pip from overwriting them with x86 or CPU-only variants. A sentinel file `.jp6_cudss0_locked` marks successful completion.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 08:37 PM EST.*
