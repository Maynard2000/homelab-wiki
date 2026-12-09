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
- **`raphael_speak.py`** — native ONNX Runtime + espeak-ng synthesis wrapper for on-device speech generation.

### Ubuntu GPU Piper Server (`deploy_raphael_tts_ubuntu.yml`)

Installs system dependencies via `apt`, creates a Python virtualenv at `/opt/piper/venv` with `onnxruntime-gpu` and `numpy`. Downloads the same **en_US-amy-medium** voice model into `/opt/piper/voices/`. Deploys a **`server.py`** HTTP server that loads the ONNX model with `CUDAExecutionProvider` (falling back to CPU), converts text to phoneme IDs via `espeak-ng --ipa=3`, runs inference, and serves synthesized audio over HTTP.

### Kokoro-82M ONNX TTS (`deploy-orin-kokoro.yml`)

Targets `agx-orin`. Creates `/opt/raphael-multimodal/tts/kokoro/`, installs `kokoro-onnx` and `soundfile` into the multimodal venv at `/opt/raphael-multimodal/venv`, and downloads the Kokoro-82M ONNX model and voices bundle from GitHub. Serves TTS on **port 8880**.

### GPT-SoVITS Fine-Tuning (`finetune-gpt-sovits.yml`)

Targets `orin-nano`. Stops the `raphael-tts` and `gpt-sovits-backend` systemd services to free unified memory. Ensures a training directory at `/opt/raphael-tts-dataset/train_sage/`, copies `run_sage_finetune.py`, and runs dataset prep + FP32 fine-tuning (SoVITS + GPT) asynchronously (up to 1800s). Restarts both services afterward and waits for port **9880** to open.

### Nightly Voice Optimizer (`nightly-tts-train.yml`)

Targets `orin-nano`. Removes the deprecated `nightly_tts_trainer.py` and deploys `autonomous_voice_optimizer.py` to the training directory. Configures a sudoers rule allowing `maynard` passwordless `systemctl` control over `gpt-sovits-backend` and `raphael-tts` only. Installs a **`raphael-tts-nightly-train.service`** (oneshot, runs at 03:00 AM daily via timer) that executes the optimizer script with the correct `LD_LIBRARY_PATH` for CUDA libraries.

---

## 4. How It Is Deployed and Wired Together

### Playbook Inventory

| Playbook | Target Host |
|----------|-------------|
| `deploy_raphael_tts_alpine.yml` | `pi4-worker-01` |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` |
| `deploy-orin-kokoro.yml` | `agx-orin` |
| `finetune-gpt-sovits.yml` | `orin-nano` |
| `nightly-tts-train.yml` | `orin-nano` |

### Key Ports and Services

- **Port 8880** — Kokoro-82M ONNX TTS inference endpoint on `orin-nano`
- **Port 9880** — GPT-SoVITS backend inference endpoint on `orin-nano`
- **systemd: `raphael-tts`** — TTS inference service on `orin-nano`
- **systemd: `gpt-sovits-backend`** — GPT-SoVITS serving process on `orin-nano`
- **systemd: `raphael-tts-nightly-train.service`** — oneshot unit triggered daily at 03:00 via `raphael-tts-nightly-train.timer`

### Data Flow

1. **Voice model download** — All playbooks fetch the `en_US-amy-medium` Piper model (or Kokoro-82M bundle) from HuggingFace/GitHub using base64-encoded URLs to prevent terminal path stripping.
2. **Reference audio extraction** — `extract_ref.sh` on Alpine pulls a YouTube clip, normalizes it to 22050 Hz mono WAV for use as a voice cloning reference.
3. **Synthesis** — Text is phonemized via `espeak-ng`, fed into the ONNX model (CPU on Alpine, CUDA on Ubuntu/Orin), and output as WAV audio.
4. **Fine-tuning loop** — The nightly optimizer on `orin-nano` autonomously retrains GPT-SoVITS weights, restarting services to load updated models.

### Directory Layouts

- `/opt/raphael-tts/` — Alpine and Ubuntu TTS root (models, refs, output, scripts)
- `/opt/piper/` — Ubuntu GPU Piper server root (venv, voices, server.py)
- `/opt/raphael-multimodal/tts/kokoro/` — Kokoro model files on Orin
- `/opt/raphael-tts-dataset/train_sage/` — GPT-SoVITS training data and scripts on Orin

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 12:30 PM EST.*
