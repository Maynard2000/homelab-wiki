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

Installs system dependencies via `apt` (`ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`). Creates a Python virtual environment at `/opt/piper/venv` and installs `numpy` and `onnxruntime-gpu`. Downloads the same en_US-amy-medium voice model into `/opt/piper/voices/`. Deploys a **`server.py`** HTTP server that:

- Loads the ONNX model with `CUDAExecutionProvider` (GPU) falling back to `CPUExecutionProvider`.
- Converts text → phoneme IDs via `espeak-ng --ipa=3`.
- Runs inference through ONNX Runtime and returns audio.

### GPT-SoVITS Deployment (`deploy-gpt-sovits.yml`)

Targets `orin-nano`. Installs build tools (`git`, `git-lfs`, `cmake`, `build-essential`), audio libraries (`ffmpeg`, `sox`, `libsox-fmt-all`), and CUDA 12.6 libraries (`cuda-libraries-12-6`, `libcudnn9-cuda-12`, `cuda-cupti-12-6`). Clones the GPT-SoVITS repo from `RVC-Boss/GPT-SoVITS` and installs Jetson-specific wheels from `nicolofranceschi/jetson-wheels` (jp6-cu126). Sets up a systemd service (`gpt-sovits-backend.service`) listening on port **9880**.

### GPT-SoVITS Fine-Tuning (`finetune-gpt-sovits.yml`)

Stops inference services (`raphael-tts`, `gpt-sovits-backend`) to free the Orin Nano's unified memory. Copies a fine-tuning pipeline script (`run_sage_finetune.py`) to `/opt/raphael-tts-dataset/train_sage/`. Runs dataset prep and FP32 fine-tuning (SoVITS + GPT) asynchronously (up to 1800s, polling every 15s). Restarts both services with the new weights and waits for port 9880 to open.

### Nightly Voice Optimizer (`nightly-tts-train.yml`)

Deploys `autonomous_voice_optimizer.py` to `orin-nano`. Configures a **sudoers rule** allowing user `maynard` to start/stop/restart `gpt-sovits-backend` and `raphael-tts` without a password. Installs a **systemd oneshot service** (`raphael-tts-nightly-train.service`) and a **timer** that triggers daily at **03:00 AM**. The optimizer runs autonomously, retraining the voice model overnight.

### Removal Playbook (`remove-gpt-sovits.yml`)

A cleanup playbook that stops and disables `gpt-sovits-backend.service`, `raphael-tts-nightly-train.service`, and `raphael-tts-nightly-train.timer`. Removes directories `/opt/gpt-sovits` and `/opt/raphael-tts-dataset`. Restores the original Kokoro TTS `server.py` from a `.kokoro.bak` backup.

---

## 4. How It Is Wired Together

### Systemd Units on `orin-nano`

| Unit | Type | Purpose |
|------|------|---------|
| `raphael-tts` | service | Kokoro-82M inference (port 8880) |
| `gpt-sovits-backend` | service | GPT-SoVITS inference (port 9880) |
| `raphael-tts-nightly-train.service` | oneshot | Voice optimizer script |
| `raphael-tts-nightly-train.timer` | timer | Triggers optimizer at 03:00 daily |

### Data Flow

1. **Text input** arrives at the TTS HTTP server (Kokoro on 8880 or GPT-SoVITS on 9880).
2. **Phoneme conversion** uses `espeak-ng` to produce IPA phoneme IDs.
3. **ONNX Runtime** (GPU-accelerated on Ubuntu/Orin, CPU on Alpine) runs inference.
4. **Audio output** is returned as WAV.
5. **Nightly optimizer** retrains GPT-SoVITS weights using verified reference clips, then restarts services.

### Key Paths

- `/opt/raphael-tts/` — Alpine TTS scripts and models
- `/opt/piper/` — Ubuntu GPU Piper server and venv
- `/opt/raphael-multimodal/tts/` — Orin Nano Kokoro server + backup
- `/opt/gpt-sovits/` — GPT-SoVITS repo and venv
- `/opt/raphael-tts-dataset/` — Training data and fine-tuning scripts

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | The core capability — converting written text into spoken audio for voice responses |
| **ONNX** | Open Neural Network Exchange | An open format for ML models; allows the same voice model to run on CPU (Alpine) and GPU (Ubuntu/Orin) without recompilation |
| **GPU** | Graphics Processing Unit | Accelerates neural network inference; critical for real-time TTS on `thinkpad-p53` and `orin-nano` |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform; version

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 12:58 AM EST.*
