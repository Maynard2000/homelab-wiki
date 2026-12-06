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

Deployed to `orin-nano` via the `nightly-tts-train.yml` playbook. It runs as a **systemd oneshot service** (`raphael-tts-nightly-train.service`) triggered daily at **03:00 AM** by a systemd timer. It has passwordless sudo access to start/stop/restart only `gpt-sovits-backend` and `raphael-tts`—nothing else—keeping the blast radius tight. It replaces the deprecated `nightly_tts_trainer.py`.

---

## 3. How It Is Deployed & Wired Together

### Playbook Inventory

| Playbook | Target Host | What It Does |
|----------|-------------|--------------|
| `deploy_tts.yml` | `pi4-worker-01` | Writes `/opt/piper/server.py` inline, sets system clock, deploys the Amy ONNX model |
| `deploy_raphael_tts_alpine.yml` | `pi4-worker-01` | Installs native Alpine ONNX TTS + audio extractor under `/opt/raphael-tts`, pulls voice model from HuggingFace via base64-encoded URLs |
| `migrate-raphael-voice.yml` | `agx-orin` | Copies `raphael.onnx` + `.json` to the voices directory, restarts `raphael-tts` systemd service, health-checks `localhost:8880/health` |
| `deploy-gpt-sovits.yml` | `orin-nano` | Installs system libs (CUDA 12.6, cuDNN 9, ffmpeg, sox), clones GPT-SoVITS repo, creates venv with JetPack 6 aarch64 PyTorch 2.8.0 wheels, force-locks cuDSS/cuSPARSELt runtime libs |
| `finetune-gpt-sovits.yml` | `orin-nano` | Stops inference services to free unified memory, copies `run_sage_finetune.py`, runs FP32 fine-tuning (async, 1800s timeout), restarts services, waits for port 9880 |
| `nightly-tts-train.yml` | `orin-nano` | Deploys `autonomous_voice_optimizer.py`, configures sudoers for TTS-only systemctl, installs systemd oneshot service + 03:00 AM timer |
| `deploy_raphael_train_z170n.yml` | `z170n` | Sets up Piper voice training pipeline under `/opt/raphael-train` with its own venv, pulls checkpoint from HuggingFace |

### Key Ports & Endpoints

| Service | Port | Node |
|---------|------|------|
| GPT-SoVITS inference API | **9880** | `orin-nano` |
| Raphael TTS health check | **8880** | `agx-orin` |

### Systemd Units on `orin-nano`

| Unit | Type | Role |
|------|------|------|
| `raphael-tts` | service | Primary TTS inference endpoint |
| `gpt-sovits-backend` | service | GPT-SoVITS neural synthesis backend |
| `raphael-tts-nightly-train.service` | oneshot | Runs `autonomous_voice_optimizer.py` |
| `raphael-tts-nightly-train.timer` | timer | Fires daily at 03:00 |

### Data Flow

```
Dialogue recordings (8 clips)
  → /opt/raphael-tts-dataset/isolated/  (UVR-isolated vocals)
  → ffmpeg preprocessing (highpass 80Hz, 32kHz mono PCM)
  → /opt/raphael-tts-dataset/train_sage/wavs/
  → BERT + HuBERT feature extraction
  → SoVITS stage-2 fine-tune → GPT fine-tune
  → /opt/gpt-sovits/custom_weights/
  → gpt-sovits-backend restarts with new weights
  → port 9880 serves updated voice
```

### Memory & Resource Coordination

The `finetune-gpt-sovits.yml` playbook explicitly **stops both `raphael-tts` and `gpt-sovits-backend`** before training begins, freeing the Orin Nano's unified memory for the GPU training workload. After training completes, both services are restarted and the playbook waits up to 120 seconds for port 9880 to become available. The nightly optimizer inherits this pattern via its sudoers rules, allowing it to cycle services autonomously without manual intervention.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 11:41 UTC.*
