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

Deployed to `orin-nano` via the `nightly-tts-train.yml` playbook. It runs as a systemd oneshot service triggered by a daily timer at **03:00 AM**. It autonomously retrains the voice model, stops/starts the inference services via passwordless sudo, and tunes delivery quality. The deprecated `nightly_tts_trainer.py` has been removed and replaced by this optimizer.

---

## 3. How It Is Deployed & Wired Together

### Playbook Inventory

| Playbook | Target Host | What It Does |
|----------|-------------|--------------|
| `deploy_tts.yml` | `pi4-worker-01` | Writes `/opt/piper/server.py` inline, sets system clock, restarts service |
| `deploy_raphael_tts_alpine.yml` | `pi4-worker-01` | Downloads ONNX model + JSON from HuggingFace (base64-encoded URLs), installs to `/opt/raphael-tts` |
| `migrate-raphael-voice.yml` | `agx-orin` | Copies `raphael.onnx` + `raphael.onnx.json` to voices dir, restarts `raphael-tts` systemd unit, health-checks `localhost:8880/health` |
| `deploy-gpt-sovits.yml` | `orin-nano` | Installs CUDA 12.6 system libs, clones GPT-SoVITS repo, creates venv with JetPack 6 aarch64 PyTorch 2.8.0 wheels, locks cuDSS/cuSPARSELt runtime |
| `finetune-gpt-sovits.yml` | `orin-nano` | Stops inference services, copies `run_sage_finetune.py`, runs FP32 fine-tuning (async, 1800s timeout), restarts services, waits for port 9880 |
| `deploy_raphael_train_z170n.yml` | `z170n` | Sets up `/opt/raphael-train` with venv, downloads Piper checkpoint (epoch 1999, step 164000) from HuggingFace |
| `nightly-tts-train.yml` | `orin-nano` | Deploys optimizer script, configures sudoers for passwordless systemctl, installs systemd oneshot service + 03:00 AM timer |

### Systemd Units & Ports

| Service | Node | Port | Type |
|---------|------|------|------|
| `raphael-tts` | `agx-orin` | 8880 | Persistent (inference) |
| `gpt-sovits-backend` | `orin-nano` | 9880 | Persistent (inference) |
| `raphael-tts-nightly-train.service` | `orin-nano` | — | Oneshot (training) |

### Data Flow

```
Source recordings (Raphael dialogue clips)
    → Isolated vocals via UVR-MDX-NET-Inst_HQ_3
    → Preprocessed WAVs (highpass 80Hz, 32kHz mono PCM)
    → BERT/HuBERT feature extraction
    → SoVITS stage-2 fine-tuning (FP32)
    → GPT prosody fine-tuning
    → /opt/gpt-sovits/custom_weights/
    → Loaded by gpt-sovits-backend on restart
```

### Key Environment Details

- **LD_LIBRARY_PATH** on `orin-nano` must include cuDSS, cuSPARSELt, CUDA 12.6 targets, and NVIDIA runtime paths for both training and inference.
- **Sudoers** (`/etc/sudoers.d/raphael-tts-train`) grants `maynard` passwordless control over only `gpt-sovits-backend` and `raphael-tts` start/stop/restart.
- **Memory management**: The fine-tuning playbook explicitly stops inference services before training to free the Orin Nano's unified memory, then restarts them afterward.
- **Wheel pinning**: PyTorch and torchaudio are force-reinstalled from JetPack 6 aarch64 wheels after every dependency install to prevent pip from pulling incompatible x86 or generic CUDA builds.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 17:17 UTC.*
