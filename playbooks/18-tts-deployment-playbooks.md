# TTS Deployment Playbooks

## Overview

The homelab runs a multi-tier text-to-speech stack across three nodes, each serving a distinct role: lightweight ONNX inference on Alpine, GPU-accelerated synthesis on Ubuntu, and high-fidelity Kokoro-82M plus GPT-SoVITS fine-tuning on an NVIDIA AGX Orin. All deployments are driven by Ansible playbooks in `homelab-iac/playbooks/`.

---

## 1. Node Inventory

| Node | Role |
|------|------|
| `worker-01` | Alpine native Piper ONNX TTS |
| `thinkpad-p53` | Ubuntu GPU-accelerated Piper server |
| `orin-nano` | Kokoro-82M TTS + GPT-SoVITS fine-tune |

> **Note:** IP addresses for these nodes are not present in the provided canonical files.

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

Installs system packages via `apt` (`ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`). Creates a Python virtualenv at `/opt/piper/venv` with `numpy` and `onnxruntime-gpu`. Downloads the same **en_US-amy-medium** voice model into `/opt/piper/voices/`. Deploys a **`server.py`** HTTP server that:

- Loads the ONNX model with `CUDAExecutionProvider` (falls back to CPU).
- Uses `espeak-ng --ipa=3` to convert text to phoneme IDs.
- Runs inference via ONNX Runtime GPU and returns audio.

### Kokoro-82M TTS (`deploy-orin-kokoro.yml`)

Targets `agx-orin`. Creates `/opt/raphael-multimodal/tts/kokoro/`. Installs `kokoro-onnx` and `soundfile` into the multimodal virtualenv at `/opt/raphael-multimodal/venv`. Downloads the Kokoro-82M ONNX model and voices bundle from GitHub. Serves TTS on **port 8880**.

### GPT-SoVITS Fine-Tuning (`finetune-gpt-sovits.yml`)

Targets `orin-nano`. Stops `raphael-tts` and `gpt-sovits-backend` systemd services to free unified memory. Ensures training directory at `/opt/raphael-tts-dataset/train_sage/`. Copies `run_sage_finetune.py` and runs FP32 fine-tuning (SoVITS + GPT) with CUDA library paths configured for aarch64. Restarts both services after training. Waits for GPT-SoVITS backend on **port 9880** (120s timeout).

### Nightly Voice Optimizer (`nightly-tts-train.yml`)

Targets `orin-nano`. Removes deprecated `nightly_tts_trainer.py`. Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`. Configures a sudoers rule allowing `maynard` passwordless control of `gpt-sovits-backend` and `raphael-tts` services only. Installs a **`raphael-tts-nightly-train.service`** (oneshot, runs as `maynard`) with a companion timer firing daily at **03:00 AM**.

---

## 4. How It Is Deployed and Wired Together

### Deployment Flow

All playbooks live in `homelab-iac/playbooks/` and are executed via Ansible with `become: true` (root). The target host is parameterized via `target_worker` variable (defaults: `worker-01` for Alpine, `thinkpad-p53` for Ubuntu). Orin playbooks hard-target `orin-nano` or `agx-orin`.

### Data Flow

1. **Voice models** are downloaded from HuggingFace (Piper) or GitHub (Kokoro) using base64-encoded URLs to prevent clipboard/terminal path stripping.
2. **Reference audio** is extracted from YouTube via `yt-dlp`, normalized with `ffmpeg`, and stored in `/refs/`.
3. **Synthesis** uses `espeak-ng` for phonemization → ONNX Runtime for inference → WAV output.
4. **Fine-tuning** on `orin-nano` uses verified Great Sage clips from `/opt/raphael-tts-dataset/` to produce improved voice weights, which are loaded by the restarted `raphael-tts` and `gpt-sovits-backend` services.

### Systemd Units (orin-nano)

- **`raphael-tts`** — main TTS inference service
- **`gpt-sovits-backend`** — GPT-SoVITS inference backend (port 9880)
- **`raphael-tts-nightly-train.service`** — oneshot unit for autonomous voice optimization (timer at 03:00 daily)

### Key Ports

- **8880** — Kokoro-82M ONNX TTS (orin-nano)
- **9880** — GPT-SoVITS backend (orin-nano)

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 03:01 PM EST.*
