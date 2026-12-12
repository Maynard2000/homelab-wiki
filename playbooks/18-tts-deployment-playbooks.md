# TTS Deployment Playbooks

## Overview

The homelab runs a multi-tier text-to-speech stack across three nodes, each serving a distinct role: lightweight ONNX inference on Alpine, GPU-accelerated synthesis on Ubuntu, and high-fidelity Kokoro-82M plus GPT-SoVITS fine-tuning on an NVIDIA AGX Orin. All deployments are driven by Ansible playbooks in `homelab-iac/playbooks/`.

---

## 1. Node Inventory

| Node | Role |
|------|------|
| `worker-01` | Alpine native Piper ONNX TTS |
| `thinkpad-p53` | Ubuntu GPU-accelerated Piper server |
| `orin-nano` (`192.168.1.116`) | Kokoro-82M TTS + GPT-SoVITS fine-tune |

---

## 2. What Is Installed and Configured

| Component | Node | Port |
|-----------|------|------|
| Piper ONNX TTS (native Alpine) | `worker-01` | — |
| Piper TTS HTTP Server (GPU) | `thinkpad-p53` | — |
| Kokoro-82M ONNX TTS | `orin-nano` | 8880 |
| GPT-SoVITS backend | `orin-nano` | 9880 |
| Nightly voice optimizer | `orin-nano` | — |

---

## 3. What Each Service Does in Plain English

### Alpine Native Piper TTS (`deploy_raphael_tts_alpine.yml`)

Installs `ffmpeg`, `yt-dlp`, `espeak-ng`, `py3-onnxruntime`, `py3-numpy`, `curl`, `bash`, and `python3` via `apk`. Downloads the **en_US-amy-medium** Piper voice model (`.onnx` + `.onnx.json`) from HuggingFace. Creates a directory tree at `/opt/raphael-tts/` with subdirectories for models, refs, output, and scripts. Deploys:

- **`extract_ref.sh`** — pulls a reference audio clip from a YouTube video (specific timestamp range), normalizes it with `ffmpeg` (highpass/lowpass/loudnorm), and saves a clean WAV reference.
- **`raphael_speak.py`** — native ONNX Runtime + espeak-ng synthesis wrapper that converts text to speech using the downloaded model.

### Ubuntu GPU Piper Server (`deploy_raphael_tts_ubuntu.yml`)

Installs system dependencies via `apt`, creates a Python virtual environment at `/opt/piper/venv`, and installs `numpy` and `onnxruntime-gpu`. Downloads the same en_US-amy-medium voice model into `/opt/piper/voices/`. Deploys a **`server.py`** HTTP server that:

- Loads the ONNX model with `CUDAExecutionProvider` (GPU) falling back to `CPUExecutionProvider`.
- Converts text → phoneme IDs via `espeak-ng --ipa=3`.
- Runs inference and returns audio.

### GPT-SoVITS Deployment (`deploy-gpt-sovits.yml`)

Installs CUDA 12.6 libraries, cuDNN 9, build tools (`cmake`, `build-essential`, `libopenblas-dev`), and audio libraries (`ffmpeg`, `sox`). Clones the GPT-SoVITS repository from GitHub, sets up a Python venv at `/opt/gpt-sovits/venv`, and installs Jetson-specific wheels for aarch64 CUDA compatibility. Registers `gpt-sovits-backend.service` as a systemd unit listening on port **9880**.

### GPT-SoVITS Fine-Tuning (`finetune-gpt-sovits.yml`)

Stops inference services (`raphael-tts`, `gpt-sovits-backend`) to free the Orin Nano's unified memory. Runs `run_sage_finetune.py` for FP32 fine-tuning of both the SoVITS and GPT components on verified "Great Sage" audio clips. Restarts services with fine-tuned weights and waits for port 9880 to open (120s timeout).

### Nightly Voice Optimizer (`nightly-tts-train.yml`)

Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`. Configures a systemd oneshot service (`raphael-tts-nightly-train.service`) triggered by a timer at **03:00 AM daily**. Grants `maynard` passwordless `systemctl` control for TTS services only via `/etc/sudoers.d/raphael-tts-train`.

### GPT-SoVITS Removal (`remove-gpt-sovits.yml`)

A cleanup playbook that restores the original Kokoro TTS `server.py` from backup, stops and disables `gpt-sovits-backend.service`, `raphael-tts-nightly-train.service`, and `raphael-tts-nightly-train.timer`, then removes `/opt/gpt-sovits` and `/opt/raphael-tts-dataset`.

---

## 4. How It's Wired Together

### Data Flow

```
Text Input → espeak-ng (phonemes) → ONNX Model (Piper/Kokoro) → Audio Output
                                   ↘ GPT-SoVITS (fine-tuned voice) → Audio Output
```

### Key Ports

- **8880** — Kokoro-82M TTS server on `orin-nano`
- **9880** — GPT-SoVITS backend on `orin-nano`

### Systemd Units on `orin-nano`

- `raphael-tts` — Kokoro-82M inference server
- `gpt-sovits-backend` — GPT-SoVITS inference on port 9880
- `raphael-tts-nightly-train.service` — oneshot training job
- `raphael-tts-nightly-train.timer` — triggers nightly training at 03:00

### Directory Layout (`orin-nano`)

- `/opt/raphael-multimodal/tts/` — Kokoro TTS server + backup
- `/opt/gpt-sovits/` — GPT-SoVITS engine + venv
- `/opt/raphael-tts-dataset/train_sage/` — training scripts and data

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Meaning | Why It Matters Here |
|------------|---------|---------------------|
| **TTS** | Text-to-Speech | The core capability — converting written text into spoken audio |
| **ONNX** | Open Neural Network Exchange | Portable model format allowing inference across hardware without recompilation |
| **GPU** | Graphics Processing Unit | Accelerates neural network inference; critical for real-time synthesis |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's parallel computing platform; required for GPU inference on Jetson |
| **cuDNN** | CUDA Deep Neural Network library | Optimized primitives for deep learning on NVIDIA GPUs |
| **FP32** | 32-bit Floating Point | Training precision; higher quality than FP16 but uses more memory |
| **IaC** | Infrastructure as Code | Ansible playbooks make deployments reproducible and version-controlled |
| **Venv** | Virtual Environment | Isolated Python package space preventing dependency conflicts |
| **WAV** | Waveform Audio File Format | Uncompressed audio format used for reference clips and output |
| **AGX Orin** | NVIDIA Jetson AGX Orin | Edge AI computer with unified memory — requires careful memory management during training |
| **SoVITS** | SoftVC VITS | A voice cloning TTS architecture that separates content from speaker characteristics |
| **Kokoro** | Kokoro-82M | A compact 82M-parameter TTS model optimized for edge deployment |
| **Piper** | Piper TTS | A fast, lightweight neural TTS system designed for local/edge use |
| **espeak-ng** | Enhanced espeak Next Generation | Phonemization engine that converts text to IPA phoneme

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 08:33 AM EST.*
