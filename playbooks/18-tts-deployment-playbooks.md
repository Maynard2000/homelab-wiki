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

Installs system dependencies via `apt`, creates a Python virtual environment at `/opt/piper/venv` with `onnxruntime-gpu` and `numpy`, and downloads the same en_US-amy-medium voice model into `/opt/piper/voices/`. Deploys a **`server.py`** HTTP server that:

- Loads the ONNX model with `CUDAExecutionProvider` for GPU-accelerated inference.
- Uses `espeak-ng` to convert text → phoneme IDs, then runs the ONNX model to produce audio.
- Exposes a `ThreadingHTTPServer` for network-accessible TTS requests.

### GPT-SoVITS Deployment (`deploy-gpt-sovits.yml`)

Targets `orin-nano`. Installs CUDA 12.6 libraries, cuDNN 9, build tools (`cmake`, `build-essential`, `libopenblas-dev`), and audio libraries (`ffmpeg`, `sox`). Clones the GPT-SoVITS repo from GitHub and sets up a dedicated Python venv at `/opt/gpt-sovits/venv`. Creates a systemd unit for the GPT-SoVITS backend service on port **9880**.

### GPT-SoVITS Fine-Tuning (`finetune-gpt-sovits.yml`)

Stops inference services (`raphael-tts`, `gpt-sovits-backend`) to free the Orin Nano's unified memory. Runs `run_sage_finetune.py` for dataset prep and FP32 fine-tuning (SoVITS + GPT phases). Restarts both services with fine-tuned weights and waits for port 9880 to open (120s timeout).

### Nightly Voice Optimizer (`nightly-tts-train.yml`)

Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`. Configures a systemd oneshot service (`raphael-tts-nightly-train.service`) triggered by a timer at **03:00 AM daily**. Grants `maynard` passwordless `systemctl` control for TTS services only via `/etc/sudoers.d/raphael-tts-train`.

### GPT-SoVITS Removal (`remove-gpt-sovits.yml`)

A cleanup playbook that restores Kokoro TTS from backup (`server.py.kokoro.bak`), stops and disables `gpt-sovits-backend`, `raphael-tts-nightly-train.service`, and `raphael-tts-nightly-train.timer`, and removes `/opt/gpt-sovits` and `/opt/raphael-tts-dataset`.

---

## 4. How It Is Wired Together

### Systemd Units on `orin-nano`

- **`raphael-tts`** — Kokoro-82M ONNX inference server (port 8880)
- **`gpt-sovits-backend`** — GPT-SoVITS v2/v3 inference backend (port 9880)
- **`raphael-tts-nightly-train.service`** — oneshot unit for nightly fine-tuning
- **`raphael-tts-nightly-train.timer`** — activates the service at 03:00 daily

### Data Flow

1. **Text input** → espeak-ng phonemization → ONNX model inference (Piper or Kokoro) → WAV output.
2. **Fine-tuning pipeline**: reference clips → dataset prep → GPT-SoVITS FP32 training → weight swap → service restart.
3. **Nightly optimizer**: timer fires → `autonomous_voice_optimizer.py` evaluates and retrains voice quality autonomously.

### Key Paths

- `/opt/raphael-tts/` — Alpine/Ubuntu Piper models and scripts
- `/opt/piper/` — Ubuntu GPU Piper venv and server
- `/opt/gpt-sovits/` — GPT-SoVITS engine and venv
- `/opt/raphael-tts-dataset/` — training datasets and fine-tuning scripts
- `/opt/raphael-multimodal/tts/` — Kokoro TTS server and backups

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Meaning | Why It Matters Here |
|------------|---------|---------------------|
| **TTS** | Text-to-Speech | The core capability—converting written text into spoken audio across all nodes. |
| **ONNX** | Open Neural Network Exchange | An open format for ML models; allows the same voice model to run on CPU (Alpine) and GPU (Ubuntu/Orin) without recompilation. |
| **GPU** | Graphics Processing Unit | Accelerates neural network inference and training; critical for real-time synthesis on `thinkpad-p53` and `orin-nano`. |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's parallel computing platform; GPT-SoVITS requires CUDA 12.6 libraries for GPU training on the Orin. |
| **cuDNN** | CUDA Deep Neural Network library | Optimized primitives for deep learning on NVIDIA GPUs; installed alongside CUDA for GPT-SoVITS. |
| **FP32** | 32-bit Floating Point | Full precision training mode used for fine-tuning; ensures quality at the cost of memory on the Orin's unified memory architecture. |
| **WAV** | Waveform Audio File Format | Uncompressed audio output format; used for reference clips and synthesis output. |
| **Venv** | Python Virtual Environment | Isolated Python package installations; prevents dependency conflicts between Piper, GPT-SoVITS, and system packages. |
| **IaC**

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 05:19 PM EST.*
