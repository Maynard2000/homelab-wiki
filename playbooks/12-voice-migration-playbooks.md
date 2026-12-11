# Voice & TTS Migration Playbooks

## Overview

The homelab's voice synthesis stack has evolved from a lightweight Piper-based TTS server on `worker-01` to a full GPT-SoVITS v2 fine-tuning pipeline with autonomous nightly retraining on the Orin Nano. This page documents what is installed, what each component does, and how everything is wired together.

---

## 1. What Is Installed & Configured

| Component | Node | Purpose |
|-----------|------|---------|
| Piper TTS (legacy) | `worker-01` | Lightweight ONNX "Amy" voice server |
| GPT-SoVITS v2 Engine | `orin-nano` | Neural TTS with fine-tuned weights, port **9880** |
| Raphael TTS Sidecar | `orin-nano` | Fast Piper-based sidecar, port **8880** |
| Nightly Voice Optimizer | `orin-nano` | Retraining at 03:00 AM via systemd timer |

> **Note:** The `z170n` (GTX 1080 Ti) node referenced in earlier revisions has been removed from the TTS pipeline. All GPU training now runs on `orin-nano`. The former `pi4-worker-01` hostname has been renamed to `worker-01` across inventory, telemetry, and playbooks.

---

## 2. What Each Service Does in Plain English

### Piper TTS Server (`/opt/piper/server.py` on `worker-01`)

A minimal Python HTTP server using `ThreadingHTTPServer` that loads the `en_US-amy-medium.onnx` voice model via `onnxruntime` and synthesizes speech from text requests. NumPy handles audio buffer manipulation. This is the original lightweight approach—fast and low-resource, but limited in voice quality. Deployed by `deploy_tts.yml`.

### GPT-SoVITS v2 Engine (`orin-nano`)

A neural text-to-speech engine cloned from the `RVC-Boss/GPT-SoVITS` repository into `/opt/gpt-sovits/repo`. It runs inside a dedicated Python venv at `/opt/gpt-sovits/venv` with JetPack 6 CUDA 12.6 PyTorch 2.8.0 wheels built for aarch64. The engine exposes an HTTP API on port **9880** managed by the `gpt-sovits-backend` systemd unit.

### Raphael TTS Sidecar (`orin-nano`)

A fast Piper-based sidecar on port **8880** managed by the `raphael-tts` systemd unit. It provides low-latency fallback speech when the heavier GPT-SoVITS model is unavailable or during training windows.

### Nightly Voice Optimizer (`orin-nano`)

An `autonomous_voice_optimizer.py` script deployed to `/opt/raphael-tts-dataset/train_sage/` that runs nightly at 03:00 AM via the `raphael-tts-nightly-train.timer` systemd timer. It autonomously retrains the voice model, stopping inference services to free the Orin Nano's unified memory, running fine-tuning, then restarting services with updated weights.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target | Role |
|----------|--------|------|
| `deploy-gpt-sovits.yml` | `orin-nano` | Full engine install |
| `finetune-gpt-sovits.yml` | `orin-nano` | One-shot fine-tune |
| `nightly-tts-train.yml` | `orin-nano` | Timer + optimizer |

**`deploy-gpt-sovits.yml`** installs system dependencies (git-lfs, cmake, ffmpeg, sox, CUDA 12.6 libraries, cuDNN 9), clones the GPT-SoVITS repo, creates the venv, installs JetPack 6 PyTorch 2.8.0 aarch64 wheels, and force-locks CUDA runtime libraries (cuDSS, cuSPARSELt) to prevent pip from pulling incompatible versions.

**`finetune-gpt-sovits.yml`** stops both `raphael-tts` and `gpt-sovits-backend` to free unified memory, copies `run_sage_finetune.py` to the training directory, executes the 5-phase pipeline (phoneme extraction → BERT features → SoVITS training → GPT training → weight export), then restarts both services and waits for port 9880 to open.

**`nightly-tts-train.yml`** removes the deprecated `nightly_tts_trainer.py`, deploys `autonomous_voice_optimizer.py`, grants `maynard` passwordless sudo for TTS service control only, installs the `raphael-tts-nightly-train.service` (Type=oneshot), and enables the 03:00 AM timer.

### Fine-Tuning Pipeline (`run_sage_finetune.py`)

The script processes 8 verified "Great Sage" voice clips from `/opt/raphael-tts-dataset/isolated/`:

1. **Prep:** ffmpeg converts clips to 32 kHz mono PCM WAV with 80 Hz highpass filter; writes `train.list`
2. **Phase 1–2:** Extracts phonemes and BERT/HuBERT features using pretrained models
3. **Phase 3:** Fine-tunes SoVITS (singer/voice model) in FP32
4. **Phase 4:** Fine-tunes GPT (text-to-semantic-token model)
5. **Phase 5:** Exports final weights to `/opt/gpt-sovits/custom_weights/`

### Systemd Units & Ports

- **`gpt-sovits-backend`** — listens on `127.0.0.1:9880`
- **`raphael-tts`** — listens on `127.0.0.1:8880`
- **`raphael-tts-nightly-train.service`** — oneshot, triggered by timer at 03:00

### Sudoers Lockdown

`/etc/sudoers.d/raphael-tts-train` restricts `maynard` to only start/stop/restart the two TTS services—no other sudo access granted.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Meaning | Why It Matters Here |
|------------|---------|---------------------|
| TTS | Text-to-Speech | Core capability—converting text to spoken audio |
| STT | Speech-to-Text | Complementary voice pipeline (input side) |
| ONNX | Open Neural Network Exchange | Format for Piper's lightweight voice model |
| CUDA | Compute Unified Device Architecture | NVIDIA's GPU computing platform for training |
| cuDNN | CUDA Deep Neural Network library | Accelerates neural network ops on GPU |
| cuDSS | CUDA Direct Sparse Solver | Runtime lib force-locked to avoid version conflicts |
| venv | Virtual Environment | Isolates Python deps from system packages |
| FP32 | 32-bit Floating Point | Training precision—higher quality, more memory |
| BERT | Bidirectional Encoder Representations from Transformers | Extracts linguistic features for phoneme alignment |
| HuBERT | Hidden-Unit BERT | Audio feature extraction from reference clips |
| PCM | Pulse Code Modulation | Raw audio format used for training WAVs |
| IaC | Infrastructure as Code | Ansible playbooks make TTS stack reproducible |
| systemd timer | Linux scheduler unit | Triggers nightly retraining at 03:00 AM |
| aarch64 | ARM 64-bit architecture | Orin Nano's CPU architecture—requires specific wheels |
| JetPack | NVIDIA's Jetson software stack | Provides CUDA/cuDNN for Orin Nano |
| UVR | Universal Voice Remover | Tool used to isolate vocals from source audio |
| OOM | Out of Memory | Why inference services are stopped during training |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 08:57 AM EST.*
