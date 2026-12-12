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

No systemd service is created; this is a CLI-driven, on-demand synthesis tool.

### Ubuntu GPU Piper Server (`deploy_raphael_tts_ubuntu.yml`)

Installs system packages (`ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`) via `apt`. Creates a Python virtual environment at `/opt/piper/venv` and installs `numpy` and `onnxruntime-gpu` (CUDA-accelerated ONNX inference). Downloads the same **en_US-amy-medium** voice model into `/opt/piper/voices/`.

Deploys **`/opt/piper/server.py`** — a `ThreadingHTTPServer` that:
- Loads the ONNX model with `CUDAExecutionProvider` (falls back to CPU).
- Converts input text → phoneme IDs via `espeak-ng --ipa=3`.
- Runs inference through the ONNX session and returns raw PCM audio.

This provides a network-accessible TTS endpoint for GPU-accelerated synthesis.

### GPT-SoVITS Deployment (`deploy-gpt-sovits.yml`)

Targets `orin-nano`. Installs heavy build dependencies: `git`, `git-lfs`, `cmake`, `build-essential`, `libopenblas-dev`, `libomp-dev`, `ffmpeg`, `sox`, CUDA 12.6 libraries, and cuDNN 9. Clones the GPT-SoVITS repository from `RVC-Boss/GPT-SoVITS` on GitHub. Installs JetPack 6 wheels for aarch64 from `nicolofranceschi/jetson-wheels`. Sets up a dedicated virtual environment at `/opt/gpt-sovits/venv`.

The backend listens on **port 9880** as a systemd service (`gpt-sovits-backend.service`).

### GPT-SoVITS Fine-Tuning (`finetune-gpt-sovits.yml`)

Stops both `raphael-tts` and `gpt-sovits-backend` to free the Orin Nano's unified memory. Copies `run_sage_finetune.py` to `/opt/raphael-tts-dataset/train_sage/` and runs dataset preparation plus FP32 fine-tuning (SoVITS + GPT stages). Sets `LD_LIBRARY_PATH` for CUDA/cuDNN/cuSPRSELT libraries. Runs asynchronously with a 1800-second timeout. Restarts both services and waits for port 9880 to confirm the backend is healthy.

### Nightly Voice Optimizer (`nightly-tts-train.yml`)

Deploys `autonomous_voice_optimizer.py` to `orin-nano`. Creates a systemd oneshot service (`raphael-tts-nightly-train.service`) and a timer that fires daily at **03:00 AM**. Grants `maynard` passwordless `systemctl` control over only the TTS services via a scoped sudoers rule at `/etc/sudoers.d/raphael-tts-train`. The optimizer autonomously retrains voice quality using fresh data.

### Removal Playbook (`remove-gpt-sovits.yml`)

A cleanup playbook that restores Kokoro TTS from backup (`server.py.kokoro.bak`), stops and disables `gpt-sovits-backend.service`, `raphael-tts-nightly-train.service`, and `raphael-tts-nightly-train.timer`, then removes `/opt/gpt-sovits` and `/opt/raphael-tts-dataset`.

---

## 4. How It's Wired Together

**Data flow:** Text input → espeak-ng phonemization → ONNX model inference (CPU on Alpine, GPU on Ubuntu/Orin) → PCM audio output.

**Port map on `orin-nano` (`192.168.1.116`):**
- **8880** — Kokoro-82M TTS server (`raphael-tts.service`)
- **9880** — GPT-SoVITS backend (`gpt-sovits-backend.service`)

**Systemd units on `orin-nano`:**
- `raphael-tts.service` — Kokoro inference server
- `gpt-sovits-backend.service` — GPT-SoVITS inference API
- `raphael-tts-nightly-train.service` + `.timer` — 03:00 daily retraining

**Ansible playbook execution order for full Orin setup:**
1. `deploy-gpt-sovits.yml` — install engine
2. `finetune-gpt-sovits.yml` — train on reference clips
3. `nightly-tts-train.yml` — schedule autonomous improvement

**Memory management:** The fine-tuning playbook explicitly stops inference services before training because the Orin Nano uses unified memory — running both simultaneously would cause OOM (Out of Memory) conditions.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| TTS | Text-to-Speech | The entire stack's purpose — converting text to spoken audio |
| ONNX | Open Neural Network Exchange | Portable model format used by Piper and Kokoro; runs on CPU and GPU |
| GPU | Graphics Processing Unit | Accelerates inference on Ubuntu and Orin nodes |
| CUDA | Compute Unified Device Architecture | NVIDIA's parallel computing platform; required for GPU inference |
| cuDNN | CUDA Deep Neural Network library | Optimized primitives for neural networks on NVIDIA hardware |
| PCM | Pulse Code Modulation | Raw audio format returned by the TTS servers |
| FP32 | 32-bit Floating Point | Precision used during fine-tuning; balances quality vs. memory |
| O

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 12:18 PM EST.*
