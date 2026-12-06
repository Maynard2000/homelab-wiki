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

A `Type=oneshot` systemd service triggered daily at **03:00 AM** via a systemd timer. It autonomously evaluates and improves voice quality and delivery characteristics without manual intervention.

---

## 3. Deployment Architecture & Data Flow

### Ansible Playbook Chain

```
deploy-gpt-sovits.yml          → Install engine on orin-nano
finetune-gpt-sovits.yml        → Train on Sage clips, restart services
nightly-tts-train.yml          → Schedule autonomous optimization
migrate-raphael-voice.yml      → Deploy custom ONNX to agx-orin
deploy_tts.yml                 → Legacy Piper deploy to pi4-worker-01
deploy_raphael_tts_alpine.yml  → Alpine ONNX deploy to worker nodes
deploy_raphael_train_z170n.yml → GPU training on z170n
```

### Key Ports & Services

| Service | Port | Node | Systemd Unit |
|---------|------|------|--------------|
| Raphael TTS (inference) | 8880 | `agx-orin` | `raphael-tts.service` |
| GPT-SoVITS Backend | 9880 | `orin-nano` | `gpt-sovits-backend.service` |
| Nightly Training Timer | — | `orin-nano` | `raphael-tts-nightly-train.timer` |

### Orin-Nano Training Flow

1. **Stop inference** — `raphael-tts` and `gpt-sovits-backend` are halted to free unified memory
2. **Run training** — `run_sage_finetune.py` executes asynchronously (up to 1800s, polled every 15s)
3. **Restart inference** — Both services restart with new weights
4. **Health check** — Playbook waits for port 9880 to open (120s timeout)

### Nightly Timer Configuration

The `raphael-tts-nightly-train.service` runs as user `maynard` with full CUDA library paths set in `LD_LIBRARY_PATH`. A sudoers rule (`/etc/sudoers.d/raphael-tts-train`) grants passwordless `systemctl` control over only the two TTS services—allowing the optimizer to stop/start inference during training windows.

### Model Provenance

Voice models are pulled from Hugging Face (`rhasppy/piper-voices` and `rhasppy/piper-checkpoints`) using base64-encoded URLs to prevent terminal path stripping during deployment. The custom `raphael.onnx` model is copied from `/tmp/raphael-voice/` to the voices directory with `0644` permissions.

### Environment Dependencies

All GPU-accelerated operations on `orin-nano` require this `LD_LIBRARY_PATH`:

```
/opt/gpt-sovits/venv/lib/python3.10/site-packages/nvidia/cudss/lib
/opt/gpt-sovits/venv/lib/python3.10/site-packages/nvidia/cusparselt/lib
/usr/local/cuda-12.6/targets/aarch64-linux/lib
/usr/local/cuda-12.6/extras/CUPTI/lib64
/usr/lib/aarch64-linux-gnu/nvidia
```

The deployment playbook force-locks `nvidia-cudss-cu12<0.6` and `nvidia-cusparselt-cu12` to ensure compatibility with JetPack 6's CUDA 12.6 runtime, then verifies `torch.cuda.is_available()` before marking the lock file `.jp6_cudss0_locked`.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 11:32 UTC.*
