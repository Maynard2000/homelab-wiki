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

A scheduled script deployed to `orin-nano` that runs daily at **03:00 AM** via a systemd timer (`raphael-tts-nightly-train.timer`). It autonomously retrains and tunes voice quality. The script has passwordless sudo access to start/stop/restart only the `gpt-sovits-backend` and `raphael-tts` systemd services—scoped via `/etc/sudoers.d/raphael-tts-train`.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbook Map

| Playbook | Target Host | What It Does |
|----------|-------------|--------------|
| `deploy_tts.yml` | `pi4-worker-01` | Writes `/opt/piper/server.py` with the Amy ONNX model, sets system clock, restarts service |
| `deploy_raphael_tts_alpine.yml` | `pi4-worker-01` | Deploys native Alpine ONNX TTS + audio extractor to `/opt/raphael-tts`, downloads voice model from HuggingFace (base64-encoded URLs to prevent clipboard stripping) |
| `migrate-raphael-voice.yml` | `agx-orin` | Copies `raphael.onnx` + `raphael.onnx.json` to voices directory, restarts `raphael-tts` systemd service, verifies health at `http://localhost:8880/health` |
| `deploy-gpt-sovits.yml` | `orin-nano` | Installs system libs (CUDA 12.6, cuDNN 9, ffmpeg, sox), clones GPT-SoVITS repo, creates venv with JetPack 6 aarch64 PyTorch 2.8.0 wheels, force-locks cuDSS/cuSPARSELt runtime libs |
| `finetune-gpt-sovits.yml` | `orin-nano` | Stops inference services to free unified memory, runs `run_sage_finetune.py` (async, 1800s timeout), restarts backend, waits for port 9880 |
| `nightly-tts-train.yml` | `orin-nano` | Removes deprecated trainer, deploys `autonomous_voice_optimizer.py`, installs systemd oneshot service + 03:00 AM timer, configures scoped sudoers |
| `deploy_raphael_train_z170n.yml` | `z170n` | Sets up Piper voice training pipeline in `/opt/raphael-train` with venv, downloads checkpoint from HuggingFace |

### Data Flow & Port Map

```
pi4-worker-01 ─── /opt/piper/server.py ──── ONNX inference (Amy voice)
agx-orin ──────── raphael-tts.service ───── port 8880 (custom raphael.onnx)
orin-nano ─────── gpt-sovits-backend ────── port 9880 (GPT-SoVITS v2 inference)
orin-nano ─────── raphael-tts-nightly-train.timer ── 03:00 daily retrain
z170n ─────────── /opt/raphael-train ─────── GPU checkpoint training (GTX 1080 Ti)
```

### Key Systemd Units on `orin-nano`

| Unit | Type | Trigger |
|------|------|---------|
| `gpt-sovits-backend` | service | On-demand inference on port 9880 |
| `raphael-tts` | service | On-demand TTS inference |
| `raphael-tts-nightly-train.service` | oneshot | Timer at 03:00 AM daily |
| `raphael-tts-nightly-train.timer` | timer | Enables the nightly service |

### Memory Management During Training

The `finetune-gpt-sovits.yml` playbook explicitly **stops** both `raphael-tts` and `gpt-sovits-backend` before training begins, then restarts them after. This is critical because the Orin Nano uses unified memory—running inference and training simultaneously would cause OOM. The training step runs asynchronously with a 1800-second (30-minute) timeout and polls every 15 seconds.

### Environment Locking

The GPT-SoVITS deployment on `orin-nano` uses a multi-step force-lock strategy: after installing requirements (with torch/torchaudio excluded), it reinstalls the JetPack 6 aarch64 wheels with `--force-reinstall --no-deps`, then pins `nvidia-cudss-cu12<0.6` and `nvidia-cusparselt-cu12`. A sentinel file `.jp6_cudss0_locked` marks completion. The `LD_LIBRARY_PATH` is explicitly set in every training/execution context to include the venv's nvidia lib paths, CUDA 12.6 targets, and CUPTI.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 13:30 UTC.*
