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

Installs system packages via `apt`, creates a Python virtual environment at `/opt/piper/venv` with `onnxruntime-gpu` and `numpy`. Downloads the same **en_US-amy-medium** voice model into `/opt/piper/voices/`. Deploys a **`server.py`** HTTP server that:

- Loads the ONNX model with `CUDAExecutionProvider` (falls back to CPU).
- Uses `espeak-ng --ipa=3` to convert text → phoneme IDs.
- Runs inference and returns WAV audio over HTTP via `ThreadingHTTPServer`.

### GPT-SoVITS Deployment (`deploy-gpt-sovits.yml`)

Installs build tools (`cmake`, `build-essential`, `git-lfs`), audio libraries (`ffmpeg`, `sox`), and CUDA 12.6 / cuDNN 9 packages on `orin-nano`. Clones the GPT-SoVITS repo from `RVC-Boss/GPT-SoVITS` on GitHub. Sets up a dedicated Python venv at `/opt/gpt-sovits/venv` with JetPack 6 wheels for aarch64. Creates a systemd unit `gpt-sovits-backend.service` listening on port **9880**.

### GPT-SoVITS Fine-Tuning (`finetune-gpt-sovits.yml`)

Stops inference services (`raphael-tts`, `gpt-sovits-backend`) to free the Orin Nano's unified memory. Copies `run_sage_finetune.py` to `/opt/raphael-tts-dataset/train_sage/`, then runs dataset prep and FP32 fine-tuning (SoVITS + GPT stages) asynchronously (30-minute timeout, 15-second poll). Restarts both services with the new weights and waits for port 9880 to open.

### Nightly Voice Optimizer (`nightly-tts-train.yml`)

Deploys `autonomous_voice_optimizer.py` to `orin-nano`. Configures a **systemd oneshot service** (`raphael-tts-nightly-train.service`) triggered daily at **03:00 AM** via a timer unit. Grants `maynard` passwordless `systemctl` control for TTS services only (scoped sudoers rule at `/etc/sudoers.d/raphael-tts-train`). The optimizer can stop/start services, retrain, and restart inference autonomously.

### GPT-SoVITS Removal (`remove-gpt-sovits.yml`)

A teardown playbook that restores the original Kokoro TTS `server.py` from backup (`server.py.kokoro.bak`), stops and disables `gpt-sovits-backend`, `raphael-tts-nightly-train.service`, and `.timer`, then removes `/opt/gpt-sovits` and `/opt/raphael-tts-dataset`.

---

## 4. How It Is Wired Together

### Playbook → Node Mapping

| Playbook | Target Host |
|----------|-------------|
| `deploy_raphael_tts_alpine.yml` | `worker-01` |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` |
| `deploy-gpt-sovits.yml` | `orin-nano` |
| `finetune-gpt-sovits.yml` | `orin-nano` |
| `nightly-tts-train.yml` | `orin-nano` |
| `remove-gpt-sovits.yml` | `192.168.1.116` |

### Data Flow

1. **Text input** arrives at the HTTP server (Ubuntu or Orin).
2. **espeak-ng** converts text to phoneme ID sequences.
3. **ONNX Runtime** (CPU on Alpine, GPU on Ubuntu/Orin) runs the voice model inference.
4. **WAV audio** is returned to the caller.
5. On `orin-nano`, the **nightly optimizer** can trigger retraining cycles using verified voice clips, updating model weights autonomously.

### Key Ports

- **8880** — Kokoro-82M TTS inference (orin-nano)
- **9880** — GPT-SoVITS backend (orin-nano)

### Systemd Units on `orin-nano`

- `raphael-tts.service` — Kokoro TTS inference server
- `gpt-sovits-backend.service` — GPT-SoVITS inference
- `raphael-tts-nightly-train.service` — oneshot optimizer (timer-triggered at 03:00)

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | Core capability—converts written text into spoken audio for the homelab assistant |
| **ONNX** | Open Neural Network Exchange | Portable model format allowing the same voice model to run on CPU (Alpine) and GPU (Ubuntu/Orin) |
| **GPU** | Graphics Processing Unit | Accelerates inference on `thinkpad-p53` and `orin-nano` for low-latency synthesis |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's parallel computing platform; required for GPU inference and fine-tuning |
| **cuDNN** | CUDA Deep Neural Network library | Optimized primitives for neural networks on NVIDIA GPUs |
| **FP32** | 32-bit Floating Point | Precision used during fine-tuning; balances quality vs. memory on the Orin's unified

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 02:16 AM EST.*
