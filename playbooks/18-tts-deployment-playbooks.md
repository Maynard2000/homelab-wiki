# TTS Deployment Playbooks

## Overview

The homelab runs a multi-tier text-to-speech stack across three nodes, each serving a distinct role: lightweight ONNX inference on Alpine, GPU-accelerated synthesis on Ubuntu, and high-fidelity Kokoro-82M plus GPT-SoVITS fine-tuning on an NVIDIA Orin Nano. All deployments are driven by Ansible playbooks in `homelab-iac/playbooks/`.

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

Installs system dependencies via `apt`, creates a Python venv at `/opt/piper/venv` with `onnxruntime-gpu` and `numpy`. Downloads the same voice model into `/opt/piper/voices/`. Deploys **`server.py`** — a `ThreadingHTTPServer` that loads the ONNX model with `CUDAExecutionProvider`, converts text to phoneme IDs via `espeak-ng`, runs GPU inference, and serves synthesized audio over HTTP.

### Kokoro-82M TTS (`deploy-orin-kokoro.yml`)

Targets `agx-orin`. Creates `/opt/raphael-multimodal/tts/kokoro/`, installs `kokoro-onnx` and `soundfile` into the multimodal venv, and downloads the Kokoro-82M ONNX model bundle from GitHub. Serves TTS on **port 8880**.

### GPT-SoVITS Fine-Tuning (`finetune-gpt-sovits.yml`)

Stops `raphael-tts` and `gpt-sovits-backend` to free unified memory, copies `run_sage_finetune.py` to `/opt/raphael-tts-dataset/train_sage/`, runs FP32 fine-tuning (SoVITS + GPT) asynchronously (up to 1800s), then restarts both services and waits for port **9880** to open.

### Nightly Voice Optimizer (`nightly-tts-train.yml`)

Deploys `autonomous_voice_optimizer.py` to the training directory. Configures a sudoers rule allowing `maynard` passwordless control of `gpt-sovits-backend` and `raphael-tts` services only. Installs a **`raphael-tts-nightly-train.service`** (oneshot, runs at 03:00 AM daily via systemd timer).

---

## 4. How It Is Deployed and Wired Together

### Playbook Execution

All playbooks live in `homelab-iac/playbooks/` and target hosts via Ansible inventory (`inventory.ini`). The Alpine playbook defaults to `worker-01`; the Ubuntu playbook defaults to `thinkpad-p53`; Orin playbooks target `orin-nano` or `agx-orin`.

### Data Flow

1. **Model download** — Base64-encoded HuggingFace URLs are decoded at runtime and fetched via `curl` with `creates:` guards for idempotency.
2. **Reference extraction** — `yt-dlp` pulls audio from YouTube, `ffmpeg` normalizes it to a 22050 Hz mono WAV for use as a voice cloning reference.
3. **Synthesis** — `espeak-ng` converts text to phoneme IDs; ONNX Runtime (CPU on Alpine, CUDA on Ubuntu/Orin) runs the model and outputs audio.
4. **Fine-tuning loop** — The nightly optimizer retrains GPT-SoVITS weights, then restarts the backend so the improved voice is served immediately.

### Systemd Units (orin-nano)

- **`raphael-tts`** — Kokoro-82M inference server (port 8880)
- **`gpt-sovits-backend`** — GPT-SoVITS inference (port 9880)
- **`raphael-tts-nightly-train.service`** — oneshot timer-triggered training job at 03:00

### Key Ports

- **8880** — Kokoro-82M ONNX TTS (orin-nano)
- **9880** — GPT-SoVITS backend (orin-nano)

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 03:45 AM EST.*
