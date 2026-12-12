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
- Converts text → phoneme IDs via `espeak-ng --ipa=3`.
- Runs the ONNX session and streams WAV audio back over HTTP.

This node serves as the primary GPU-backed synthesis endpoint for the homelab.

### GPT-SoVITS Deployment (`deploy-gpt-sovits.yml`)

Targets `orin-nano`. Installs heavy build and audio libraries (`cmake`, `build-essential`, `libopenblas-dev`, `ffmpeg`, `sox`, CUDA 12.6 libraries, cuDNN 9). Clones the GPT-SoVITS repository from GitHub, sets up a Python venv at `/opt/gpt-sovits/venv`, and installs Jetson-specific wheels (jp6-cu126) for ARM64 CUDA compatibility. Registers a `gpt-sovits-backend.service` systemd unit.

### GPT-SoVITS Fine-Tuning (`finetune-gpt-sovits.yml`)

Stops inference services (`raphael-tts`, `gpt-sovits-backend`) to free the Orin Nano's unified memory. Runs `run_sage_finetune.py` asynchronously (up to 1800s) to perform FP32 fine-tuning of both the SoVITS and GPT components on verified "Great Sage" audio clips. Restarts services with the new weights and waits for port 9880 to confirm the backend is live.

### Nightly Voice Optimizer (`nightly-tts-train.yml`)

Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`. Configures a systemd oneshot service (`raphael-tts-nightly-train.service`) triggered by a timer at **03:00 AM daily**. Grants `maynard` passwordless `systemctl` control over only the TTS services via a scoped sudoers drop-in at `/etc/sudoers.d/raphael-tts-train`.

### GPT-SoVITS Removal (`remove-gpt-sovits.yml`)

A cleanup playbook that restores Kokoro TTS from backup (`server.py.kokoro.bak`), stops and disables `gpt-sovits-backend.service`, `raphael-tts-nightly-train.service`, and `raphael-tts-nightly-train.timer`, and removes `/opt/gpt-sovits` and `/opt/raphael-tts-dataset`.

---

## 4. How It Is Wired Together

### Data Flow

```
Text Input → espeak-ng (phoneme IDs) → ONNX Runtime (Piper/Kokoro) → WAV Audio
                                      → GPT-SoVITS (fine-tuned voice) → WAV Audio
```

### Key Ports on `orin-nano` (`192.168.1.116`)

- **8880** — Kokoro-82M ONNX TTS HTTP server
- **9880** — GPT-SoVITS backend API

### Systemd Units (orin-nano)

- `raphael-tts.service` — Kokoro TTS inference
- `gpt-sovits-backend.service` — GPT-SoVITS inference
- `raphael-tts-nightly-train.service` — oneshot nightly optimizer
- `raphael-tts-nightly-train.timer` — 03:00 daily trigger

### Playbook Execution Order

1. `deploy_raphael_tts_alpine.yml` → worker nodes (lightweight fallback)
2. `deploy_raphael_tts_ubuntu.yml` → GPU compute node
3. `deploy-gpt-sovits.yml` → orin-nano (high-fidelity engine)
4. `finetune-gpt-sovits.yml` → orin-nano (custom voice training)
5. `nightly-tts-train.yml` → orin-nano (autonomous improvement)

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| TTS | Text-to-Speech | The entire stack's purpose — converting text to spoken audio |
| ONNX | Open Neural Network Exchange | Portable model format used by Piper and Kokoro for cross-platform inference |
| GPU | Graphics Processing Unit | Accelerates neural inference; Ubuntu node and Orin both leverage CUDA |
| CUDA | Compute Unified Device Architecture | NVIDIA's parallel computing platform; required for GPU TTS inference |
| cuDNN | CUDA Deep Neural Network library | Optimized primitives for deep learning on NVIDIA GPUs |
| WAV | Waveform Audio File Format | Output audio format produced by all TTS services |
| FP32 | 32-bit Floating Point | Precision used during fine-tuning; balances quality vs. memory on Orin |
| IaC | Infrastructure as Code | All deployments are declarative Ansible playbooks, not manual setup |
| systemd | System and Service Manager | Linux init system managing TTS services and timers |
| venv | Virtual Environment | Isolated Python environments preventing dependency conflicts |
| AGX Orin | NVIDIA Jetson AGX Orin | Edge AI computer with unified memory; hosts the highest-fidelity TTS |
| espeak-ng | Enhanced Speech Synthesis (next-gen) | Phonem

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 04:48 AM EST.*
