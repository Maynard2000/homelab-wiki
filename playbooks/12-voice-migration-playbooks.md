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

Deployed to `orin-nano` via the `nightly-tts-train.yml` playbook. Runs as a systemd oneshot service triggered by a daily timer at **03:00 AM**. It autonomously manages the TTS service lifecycle—stopping inference services to free unified memory on the Orin Nano, running training passes, then restarting the backend. A dedicated sudoers rule (`/etc/sudoers.d/raphael-tts-train`) grants the `maynard` user passwordless `systemctl` control over only `gpt-sovits-backend` and `raphael-tts` (start/stop/restart).

---

## 3. How It Is Deployed & Wired Together

### Playbook-to-Node Mapping

| Playbook | Target Host | Key Actions |
|----------|-------------|-------------|
| `deploy_tts.yml` | `pi4-worker-01` | Writes `/opt/piper/server.py`, sets system clock, deploys Amy ONNX voice |
| `deploy_raphael_tts_alpine.yml` | `pi4-worker-01` | Installs native Alpine ONNX inference stack under `/opt/raphael-tts`, downloads voice model from HuggingFace (base64-encoded URLs to prevent terminal path stripping) |
| `migrate-raphael-voice.yml` | `agx-orin` | Copies `raphael.onnx` + `raphael.onnx.json` to voices directory, restarts `raphael-tts` systemd unit, verifies health at `http://localhost:8880/health` |
| `deploy-gpt-sovits.yml` | `orin-nano` | Installs CUDA 12.6 system libs, clones GPT-SoVITS repo, creates venv with JetPack 6 aarch64 PyTorch 2.8.0 wheels, force-locks cuDSS/cuSPARSELt runtime libs |
| `finetune-gpt-sovits.yml` | `orin-nano` | Stops inference services, runs `run_sage_finetune.py` (async, 1800s timeout), restarts backend, waits for port 9880 |
| `nightly-tts-train.yml` | `orin-nano` | Deploys optimizer script, installs sudoers rule, creates `raphael-tts-nightly-train.service` (oneshot), enables 03:00 AM timer |
| `deploy_raphael_train_z170n.yml` | `z170n` | Sets up `/opt/raphael-train` with venv, downloads Piper checkpoint (epoch 1999, step 164000) from HuggingFace |

### Systemd Units & Ports

| Unit | Node | Type | Port |
|------|------|------|------|
| `raphael-tts` | `agx-orin` | service | **8880** |
| `gpt-sovits-backend` | `orin-nano` | service | **9880** |
| `raphael-tts-nightly-train.service` | `orin-nano` | oneshot | — |
| `raphael-tts-nightly-train.timer` | `orin-nano` | timer | — |

### Data Flow

```
Source Audio (Raphael dialogue clips)
    │
    ▼
/opt/raphael-tts-dataset/isolated/   ← UVR-MDX-NET vocal separation
    │
    ▼
/opt/raphael-tts-dataset/train_sage/wavs/   ← ffmpeg: highpass 80Hz, 32kHz mono PCM
    │
    ▼
run_sage_finetune.py (BERT → HuBERT → SoVITS stage 2 → GPT)
    │
    ▼
/opt/gpt-sovits/custom_weights/   ← fine-tuned model weights
    │
    ▼
gpt-sovits-backend (port 9880)   ← serves inference with new weights
```

### Critical Environment Details

The `LD_LIBRARY_PATH` for all GPU operations on `orin-nano` must include the venv's NVIDIA library paths (`cudss`, `cusparselt`) plus system CUDA 12.6 paths. This is set in both the systemd unit and the finetune playbook's shell task. The nightly optimizer runs as user `maynard` with working directory `/opt/raphael-tts-dataset/train_sage`.

The `finetune-gpt-sovits.yml` playbook uses `async: 1800` with `poll: 15` to allow up to 30 minutes for training while checking progress every 15 seconds. After training completes, it restarts both `gpt-sovits-backend` and `raphael-tts`, then waits up to 120 seconds for port 9880 to become available before declaring success.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 19:22 UTC.*
