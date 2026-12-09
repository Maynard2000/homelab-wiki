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

Installs system dependencies via `apt`, creates a Python virtualenv at `/opt/piper/venv` with `onnxruntime-gpu` and `numpy`. Downloads the same **en_US-amy-medium** voice model into `/opt/piper/voices/`. Deploys **`server.py`** — a `ThreadingHTTPServer` that loads the ONNX model with `CUDAExecutionProvider`, runs espeak-ng for phoneme ID mapping, and serves synthesized audio over HTTP.

### Kokoro-82M ONNX TTS (`deploy-orin-kokoro.yml`)

Targets `agx-orin`. Creates `/opt/raphael-multimodal/tts/kokoro/`, installs `kokoro-onnx` and `soundfile` into the multimodal venv, and downloads the Kokoro-82M ONNX model and voices bundle from GitHub. Serves on **port 8880**.

### GPT-SoVITS Fine-Tuning (`finetune-gpt-sovits.yml`)

Stops `raphael-tts` and `gpt-sovits-backend` systemd services to free unified memory on the Orin Nano. Ensures training directory `/opt/raphael-tts-dataset/train_sage/` exists, copies `run_sage_finetune.py`, and runs FP32 fine-tuning (SoVITS + GPT) asynchronously (up to 30 minutes). Restarts both services and waits for port **9880** to open.

### Nightly Voice Optimizer (`nightly-tts-train.yml`)

Removes the deprecated `nightly_tts_trainer.py` and deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`. Configures a sudoers rule allowing `maynard` passwordless control of `gpt-sovits-backend` and `raphael-tts` services only. Installs a **oneshot** systemd unit (`raphael-tts-nightly-train.service`) triggered by a daily **03:00 AM timer** (`raphael-tts-nightly-train.timer`).

---

## 4. How It Is Deployed and Wired Together

### Playbook → Node Mapping

| Playbook | Target Host |
|----------|-------------|
| `deploy_raphael_tts_alpine.yml` | `pi4-worker-01` |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` |
| `deploy-orin-kokoro.yml` | `agx-orin` |
| `finetune-gpt-sovits.yml` | `orin-nano` |
| `nightly-tts-train.yml` | `orin-nano` |

### Key Ports and Services

- **Kokoro-82M** listens on `127.0.0.1:8880` on `orin-nano`.
- **GPT-SoVITS backend** listens on `127.0.0.1:9880` on `orin-nano`.
- **Piper HTTP server** on `thinkpad-p53` runs via `server.py` (port not specified in canonical files).
- **Nightly timer** (`raphael-tts-nightly-train.timer`) fires daily at 03:00 on `orin-nano`.

### Data Flow

1. **Reference extraction** (`extract_ref.sh` on `pi4-worker-01`) pulls and normalizes audio from YouTube → saved to `/opt/raphael-tts/refs/`.
2. **Synthesis** uses espeak-ng for phoneme IDs → ONNX Runtime (CPU on Alpine, GPU on Ubuntu) → WAV output.
3. **Fine-tuning** on `orin-nano` uses verified Great Sage clips from `/opt/raphael-tts-dataset/` to train GPT-SoVITS weights, then restarts inference services with updated models.
4. **Nightly optimizer** autonomously re-trains and restarts services at 03:00 daily.

### Systemd Units on `orin-nano`

- `raphael-tts` — Kokoro-82M inference service
- `gpt-sovits-backend` — GPT-SoVITS inference on port 9880
- `raphael-tts-nightly-train.service` — oneshot unit for autonomous voice optimization
- `raphael-tts-nightly-train.timer` — daily 03:00 trigger

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 03:37 PM EST.*
