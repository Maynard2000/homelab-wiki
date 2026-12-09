# TTS Deployment Playbooks

## Overview

The homelab runs a multi-tier text-to-speech stack across three nodes: an **Alpine-based worker** (`pi4-worker-01`) for lightweight ONNX inference, an **Ubuntu compute node** (`thinkpad-p53`) for GPU-accelerated Piper synthesis, and an **NVIDIA Orin Nano** (`orin-nano`) for Kokoro-82M ONNX TTS and GPT-SoVITS fine-tuning. All deployments are driven by Ansible playbooks in `homelab-iac/playbooks/`.

---

## 1. Node Inventory

> **Note:** IP addresses for these nodes are not present in the provided canonical files.

| Node | Role |
|------|------|
| `pi4-worker-01` | Alpine native Piper ONNX TTS |
| `thinkpad-p53` | Ubuntu GPU-accelerated Piper server |
| `orin-nano` | Kokoro-82M TTS + GPT-SoVITS fine-tune |

---

## 2. What Is Installed and Configured

| Component | Node | Port |
|-----------|------|------|
| Piper ONNX TTS (native Alpine) | `pi4-worker-01` | — |
| Piper TTS HTTP Server (GPU) | `thinkpad-p53` | — |
| Kokoro-82M ONNX TTS | `orin-nano` | 8880 |
| GPT-SoVITS backend | `orin-nano` | 9880 |
| Nightly voice optimizer | `orin-nano` | — |

---

## 3. What Each Service Does in Plain English

### Alpine Native Piper TTS (`deploy_raphael_tts_alpine.yml`)

Installs `ffmpeg`, `yt-dlp`, `espeak-ng`, `py3-onnxruntime`, `py3-numpy`, `curl`, `bash`, and `python3` via `apk`. Downloads the **en_US-amy-medium** Piper voice model (`.onnx` + `.onnx.json`) from HuggingFace. Creates a directory tree at `/opt/raphael-tts/` with subdirectories for models, refs, output, and scripts. Deploys:

- **`extract_ref.sh`** — pulls a reference audio clip from a YouTube video (specific timestamp range), normalizes it with `ffmpeg` (highpass/lowpass/loudnorm), and saves a clean WAV reference.
- **`raphael_speak.py`** — native ONNX Runtime + espeak-ng synthesis wrapper that converts text to speech using the downloaded Piper model.

### Ubuntu GPU Piper Server (`deploy_raphael_tts_ubuntu.yml`)

Installs system dependencies via `apt` (`ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`). Creates a Python virtual environment at `/opt/piper/venv` with `numpy` and `onnxruntime-gpu`. Downloads the same **en_US-amy-medium** voice model into `/opt/piper/voices/`. Deploys a **`server.py`** HTTP server that:

- Loads the ONNX model with `CUDAExecutionProvider` (GPU) falling back to `CPUExecutionProvider`.
- Uses `espeak-ng --ipa=3` for phoneme ID mapping.
- Serves TTS requests over HTTP via `ThreadingHTTPServer`.

### Kokoro-82M ONNX TTS (`deploy-orin-kokoro.yml`)

Targets `agx-orin`. Creates `/opt/raphael-multimodal/tts/kokoro/`. Installs `kokoro-onnx` and `soundfile` into the multimodal virtualenv at `/opt/raphael-multimodal/venv`. Downloads the Kokoro-82M ONNX model and voices bundle from GitHub. Serves TTS on **port 8880**.

### GPT-SoVITS Fine-Tuning (`finetune-gpt-sovits.yml`)

Targets `orin-nano`. Stops `raphael-tts` and `gpt-sovits-backend` systemd services to free unified memory. Ensures training directory at `/opt/raphael-tts-dataset/train_sage/`. Copies and runs `run_sage_finetune.py` (async, 1800s timeout) using the GPT-SoVITS venv at `/opt/gpt-sovits/venv` with CUDA library paths configured. Restarts both services and waits for port **9880** to open.

### Nightly Voice Optimizer (`nightly-tts-train.yml`)

Targets `orin-nano`. Removes deprecated `nightly_tts_trainer.py`. Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`. Configures a sudoers rule allowing `maynard` passwordless `systemctl` control of `gpt-sovits-backend` and `raphael-tts` only. Installs a **`raphael-tts-nightly-train.service`** (oneshot, runs at 03:00 AM daily via timer) that executes the optimizer script with full CUDA `LD_LIBRARY_PATH`.

---

## 4. How It Is Deployed and Wired Together

All playbooks live in `homelab-iac/playbooks/` and run with `become: true` (root). The user context defaults to `maynard` via `ansible_user`.

**Data flow:**

- **Voice models** are downloaded from HuggingFace (Piper) or GitHub (Kokoro) using base64-encoded URLs to prevent terminal path stripping.
- **Reference audio** is extracted from YouTube via `yt-dlp`, normalized with `ffmpeg`, and stored under `/opt/raphael-tts/refs/`.
- **Fine-tuning datasets** are prepared in `/opt/raphael-tts-dataset/` on `orin-nano`.

**Systemd units on `orin-nano`:**

- `raphael-tts` — main TTS inference service
- `gpt-sovits-backend` — GPT-SoVITS inference on port 9880
- `raphael-tts-nightly-train.service` — oneshot optimizer triggered by timer at 03:00

**Key ports:**

- **8880** — Kokoro-82M ONNX TTS (orin-nano)
- **9880** — GPT-SoVITS backend (orin-nano)

**Migration:** A `migrate-raphael-voice.yml` playbook exists for voice migration tasks with health-check verification.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 09:24 AM EST.*
