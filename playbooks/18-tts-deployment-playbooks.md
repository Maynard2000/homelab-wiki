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

Installs system dependencies (`ffmpeg`, `yt-dlp`, `python3`, `espeak-ng`, `curl`) via `apt`, then creates a Python virtual environment at `/opt/piper/venv` with `numpy` and `onnxruntime-gpu`. Downloads the same en_US-amy-medium voice model into `/opt/piper/voices/`. Deploys a **`server.py`** HTTP server that:

- Loads the ONNX model with `CUDAExecutionProvider` (GPU) falling back to `CPUExecutionProvider`.
- Converts text → phoneme IDs via `espeak-ng --ipa=3`.
- Runs inference and returns audio.

### GPT-SoVITS Deployment (`deploy-gpt-sovits.yml`)

Deploys the GPT-SoVITS v2/v3 engine on `orin-nano` (`192.168.1.116`). Installs CUDA 12.6 libraries, cuDNN 9, build tools (`cmake`, `build-essential`, `libopenblas-dev`), and audio libraries (`ffmpeg`, `sox`). Clones the GPT-SoVITS repo from GitHub into `/opt/gpt-sovits/`, creates a Python venv, and installs Jetson-specific wheels from `nicolofranceschi/jetson-wheels` (jp6-cu126 release). Registers a `gpt-sovits-backend.service` systemd unit listening on port **9880**.

### GPT-SoVITS Fine-Tuning (`finetune-gpt-sovits.yml`)

Stops inference services (`raphael-tts`, `gpt-sovits-backend`) to free the Orin Nano's unified memory. Copies a fine-tuning pipeline script (`run_sage_finetune.py`) into `/opt/raphael-tts-dataset/train_sage/`, then runs dataset prep and FP32 fine-tuning (SoVITS + GPT stages) asynchronously (up to 30 minutes). Restarts both services with the new weights and waits for port 9880 to open.

### Nightly Voice Optimizer (`nightly-tts-train.yml`)

Deploys `autonomous_voice_optimizer.py` to `orin-nano`. Creates a systemd oneshot service (`raphael-tts-nightly-train.service`) and a timer that fires daily at **03:00 AM**. Grants `maynard` passwordless `systemctl` control for TTS services only via a scoped sudoers drop-in at `/etc/sudoers.d/raphael-tts-train`. The optimizer autonomously retrains voice quality using fresh data.

### GPT-SoVITS Removal (`remove-gpt-sovits.yml`)

A rollback playbook that restores Kokoro TTS as the primary engine on `orin-nano`. Stops and disables `gpt-sovits-backend.service`, `raphael-tts-nightly-train.service`, and `raphael-tts-nightly-train.timer`. Removes `/opt/gpt-sovits` and `/opt/raphael-tts-dataset`. Restores the original Kokoro `server.py` from a `.kokoro.bak` backup.

---

## 4. How It's Wired Together

### Data Flow

1. **Text input** arrives at the appropriate TTS endpoint (HTTP on `orin-nano:8880` for Kokoro, `orin-nano:9880` for GPT-SoVITS, or local script on `worker-01`/`thinkpad-p53`).
2. **Phonemization** — `espeak-ng` converts text to IPA phoneme IDs.
3. **Inference** — ONNX Runtime (CPU on Alpine, GPU on Ubuntu/Orin) generates audio waveforms.
4. **Output** — WAV audio is written to `/opt/raphael-tts/output/` or streamed back via HTTP.

### Systemd Units on `orin-nano`

- `raphael-tts.service` — Kokoro-82M inference server (port 8880)
- `gpt-sovits-backend.service` — GPT-SoVITS inference server (port 9880)
- `raphael-tts-nightly-train.service` — oneshot training job triggered by timer at 03:00

### Playbook Execution Order

- **Initial deploy**: `deploy-gpt-sovits.yml` → `finetune-gpt-sovits.yml` → `nightly-tts-train.yml`
- **Alpine/Ubuntu nodes**: `deploy_raphael_tts_alpine.yml` and `deploy_raphael_tts_ubuntu.yml` are independent, run per-node.
- **Rollback**: `remove-gpt-sovits.yml` cleanly removes GPT-SoVITS and restores Kokoro.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | The core capability — converting written text into spoken audio for the homelab assistant. |
| **ONNX** | Open Neural Network Exchange | An open format for ML models that enables cross-platform inference (CPU on Alpine, GPU on Ubuntu/Orin) without recompilation. |
| **GPU** | Graphics Processing Unit | Accelerates neural network inference; `onnxruntime-gpu` uses CUDA for ~10× faster synthesis vs CPU. |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's parallel computing platform; CUDA 12.6 is installed on `orin-nano` for GPU-accelerated TTS. |
| **cuDNN**

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 01:33 PM EST.*
