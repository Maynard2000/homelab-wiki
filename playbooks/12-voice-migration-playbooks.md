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

A scheduled script deployed to `orin-nano` that runs daily at **03:00 AM** via a systemd timer. It autonomously retrains the voice model, restarting and stopping the `gpt-sovits-backend` and `raphael-tts` services as needed. The user `maynard` is granted passwordless `systemctl` control over only those two services via a scoped sudoers rule at `/etc/sudoers.d/raphael-tts-train`.

---

## 3. How It Is Deployed & Wired Together

### Playbook Inventory

| Playbook | Target Host | What It Does |
|----------|-------------|--------------|
| `deploy_tts.yml` | `pi4-worker-01` | Writes `/opt/piper/server.py` with the Amy ONNX model, sets system clock, restarts the TTS service |
| `deploy_raphael_tts_alpine.yml` | `pi4-worker-01` | Deploys native Alpine ONNX inference and audio extraction tools; downloads voice model and JSON config from HuggingFace (base64-encoded URLs to prevent terminal path stripping) |
| `migrate-raphael-voice.yml` | `agx-orin` | Copies custom `raphael.onnx` + `raphael.onnx.json` to the voices directory, restarts `raphael-tts` systemd service, then health-checks `http://localhost:8880/health` with retries |
| `deploy-gpt-sovits.yml` | `orin-nano` | Installs system libraries (CUDA 12.6, cuDNN 9, ffmpeg, sox), clones the GPT-SoVITS repo, creates a Python venv, installs JetPack 6 aarch64 PyTorch 2.8.0 wheels, locks cuDSS/cuSPARSELt runtime libs, and verifies `torch.cuda.is_available()` |
| `finetune-gpt-sovits.yml` | `orin-nano` | Stops inference services to free unified memory, copies `run_sage_finetune.py`, runs FP32 fine-tuning (async, 1800s timeout), restarts `gpt-sovits-backend` and `raphael-tts`, waits for port 9880 |
| `deploy_raphael_train_z170n.yml` | `z170n` | Sets up a Piper voice training pipeline with a venv at `/opt/raphael-train/.venv`, downloads a checkpoint (epoch 1999, step 164000) from HuggingFace |
| `nightly-tts-train.yml` | `orin-nano` | Removes deprecated `nightly_tts_trainer.py`, deploys `autonomous_voice_optimizer.py`, installs sudoers rule, creates `raphael-tts-nightly-train.service` (oneshot, user `maynard`), enables a daily 03:00 AM timer |

### Systemd Units on `orin-nano`

| Unit | Type | Role |
|------|------|------|
| `raphael-tts` | service | Serves the TTS inference API (port 8880 on `agx-orin`, also referenced on `orin-nano`) |
| `gpt-sovits-backend` | service | GPT-SoVITS neural inference backend on **port 9880** |
| `raphael-tts-nightly-train.service` | oneshot | Runs `autonomous_voice_optimizer.py` with full CUDA `LD_LIBRARY_PATH` |
| `raphael-tts-nightly-train.timer` | timer | Triggers the nightly training at 03:00 AM daily |

### Data Flow Summary

```
Source Audio (Raphael dialogue clips)
  → Isolated vocals in /opt/raphael-tts-dataset/isolated/
    → Preprocessed WAVs (highpass 80Hz, 32kHz mono) in train_sage/wavs/
      → BERT + HuBERT feature extraction
        → SoVITS stage-2 fine-tuning (FP32)
          → GPT fine-tuning
            → Weights → /opt/gpt-sovits/custom_weights/
              → gpt-sovits-backend restart → inference on :9880
```

### Key Ports

| Port | Service | Node |
|------|---------|------|
| **8880** | `raphael-tts` health & inference | `agx-orin` |
| **9880** | `gpt-sovits-backend` neural TTS | `orin-nano` |

### Critical Environment

All CUDA-dependent services on `orin-nano` require an explicit `LD_LIBRARY_PATH` pointing to the venv's `nvidia/cudss/lib`, `nvidia/cusparselt/lib`, and system CUDA 12.6 paths. This is set in both the systemd unit and the Ansible shell tasks to ensure PyTorch can locate the correct runtime libraries on the Jetson's aarch64 platform.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 15:19 UTC.*
