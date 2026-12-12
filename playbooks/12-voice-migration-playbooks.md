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

A neural text-to-speech engine cloned from the `RVC-Boss/GPT-SoVITS` repository into `/opt/gpt-sovits/repo`. It runs inside a dedicated Python venv at `/opt/gpt-sovits/venv` with JetPack 6 CUDA 12.6 PyTorch 2.8.0 wheels built for aarch64. The engine listens on port **9880** and is managed by the `gpt-sovits-backend` systemd unit. It uses a two-stage architecture: a SoVITS (S2) model for mel-spectrogram generation and a GPT (S1) model for token prediction, combined with BERT and HuBERT feature extractors for phoneme and speaker conditioning.

### Raphael TTS Sidecar (`orin-nano`)

A fast Piper-based sidecar on port **8880**, managed by the `raphael-tts` systemd unit. It serves as a low-latency fallback and is restarted alongside the GPT-SoVITS backend after fine-tuning completes.

### Nightly Voice Optimizer (`orin-nano`)

Deployed by `nightly-tts-train.yml`, this replaces the deprecated `nightly_tts_trainer.py` with `autonomous_voice_optimizer.py`. It runs as a `oneshot` systemd service (`raphael-tts-nightly-train.service`) triggered daily at **03:00 AM** by `raphael-tts-nightly-train.timer`. The optimizer has passwordless `sudo` access to start/stop/restart only `gpt-sovits-backend` and `raphael-tts` via a scoped sudoers rule at `/etc/sudoers.d/raphael-tts-train`.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbook Pipeline

Three playbooks orchestrate the full lifecycle:

- **`deploy-gpt-sovits.yml`** — Installs system dependencies (CUDA 12.6, cuDNN 9, ffmpeg, sox, cmake), clones the GPT-SoVITS repo, creates the venv, installs JetPack 6 PyTorch 2.8.0 aarch64 wheels, and force-locks CUDA runtime libraries (cuDSS, cuSPARSELt). A sentinel file `.jp6_cudss0_locked` prevents redundant reinstallation.
- **`finetune-gpt-sovits.yml`** — Stops both inference services to free the Orin Nano's unified memory, copies `run_sage_finetune.py`, runs the 5-phase fine-tuning pipeline (async, 1800s timeout), then restarts both services and waits for port 9880 to open.
- **`nightly-tts-train.yml`** — Deploys the autonomous optimizer, configures scoped sudoers, installs the systemd oneshot service and timer.

### Fine-Tuning Data Flow (`run_sage_finetune.py`)

The script processes eight verified "Great Sage" voice clips from `/opt/raphael-tts-dataset/isolated/`:

1. **Prep** — Each source WAV is high-passed at 80 Hz, resampled to 32 kHz mono PCM via ffmpeg, and written to `/opt/raphael-tts-dataset/train_sage/wavs/`. A `train.list` file maps each clip to its transcript.
2. **Phoneme & BERT Extraction** — Uses `chinese-roberta-wwm-ext-large` and `chinese-hubert-base` pretrained models to extract phoneme and HuBERT features.
3. **SoVITS (S2) Fine-Tune** — Trains the S2 model from `s2G2333k.pth` / `s2D2333k.pth` pretrained weights in FP32.
4. **GPT (S1) Fine-Tune** — Trains the S1 token model from `s1bert25hz-5kh-longer` checkpoint.
5. **Weight Export** — Final weights are saved to `/opt/gpt-sovits/custom_weights/` under the experiment name `raphael_sage`.

### Systemd Units & Ports

| Unit | Port | Role |
|------|------|------|
| `gpt-sovits-backend` | 9880 | Neural TTS inference |
| `raphael-tts` | 8880 | Piper sidecar fallback |
| `raphael-tts-nightly-train` | — | Oneshot optimizer (timer-triggered) |

All three units run on `orin-nano`. The `LD_LIBRARY_PATH` is explicitly set in both the systemd service and the finetune playbook to include CUDA 12.6, cuDSS, and cuSPARSELt library paths for aarch64.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | The core capability—converting text to spoken audio for Raphael's voice |
| **STT** | Speech-to-Text | The inverse pipeline (faster-whisper); complements TTS for full voice I/O |
| **ONNX** | Open Neural Network Exchange | Portable model format used by the legacy Piper TTS server |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform; JetPack 6 ships CUDA 12.6 on Orin Nano |
| **cuDNN** | CUDA Deep Neural Network library | GPU-accelerated primitives for neural network operations |
| **cuDSS** | CUDA Direct Sparse Solver | Sparse linear algebra library force-locked to <0.6 for compatibility |
| **BERT** | Bidirectional Encoder Representations from Transformers | Used for phoneme/text feature extraction during fine-tuning |
| **HuBERT** | Hidden-Unit BERT | Self-supervised speech representation model for speaker conditioning |
| **PCM** | Pulse-Code Modulation | Raw audio format (pcm_s16le) used for training WAV files |
| **IaC** | Infrastructure as Code | Ansible playbooks that declaratively deploy and configure the entire TTS stack

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 03:16 PM EST.*
