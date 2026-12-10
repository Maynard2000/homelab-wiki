# TTS Deployment Playbooks

## Overview

The homelab runs a multi-tier text-to-speech stack across three nodes, each serving a distinct role: lightweight ONNX inference on Alpine, GPU-accelerated synthesis on Ubuntu, and high-fidelity Kokoro-82M plus GPT-SoVITS fine-tuning on an NVIDIA Orin Nano. All deployments are driven by Ansible playbooks in `homelab-iac/playbooks/`.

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

Installs system dependencies via `apt` (`ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`). Creates a Python virtualenv at `/opt/piper/venv` with `numpy` and `onnxruntime-gpu`. Downloads the same **en_US-amy-medium** voice model into `/opt/piper/voices/`. Deploys a **`server.py`** HTTP server that:

- Loads the ONNX model with `CUDAExecutionProvider` (GPU) and falls back to `CPUExecutionProvider`.
- Uses `espeak-ng` for phoneme ID mapping.
- Serves synthesized audio over HTTP via `ThreadingHTTPServer`.

### Kokoro-82M ONNX TTS (`deploy-orin-kokoro.yml`)

Targets `agx-orin`. Creates `/opt/raphael-multimodal/tts/kokoro/`. Installs `kokoro-onnx` and `soundfile` into the multimodal venv at `/opt/raphael-multimodal/venv`. Downloads the Kokoro-82M ONNX model and voices bundle from GitHub. Serves TTS on **port 8880**.

### GPT-SoVITS Fine-Tuning (`finetune-gpt-sovits.yml`)

Targets `orin-nano`. Stops `raphael-tts` and `gpt-sovits-backend` systemd services to free unified memory. Ensures training directory at `/opt/raphael-tts-dataset/train_sage/`. Copies `run_sage_finetune.py` and runs dataset prep + FP32 fine-tuning (SoVITS + GPT) with CUDA library paths configured for aarch64. Restarts both services and waits for GPT-SoVITS backend on **port 9880** (120s timeout).

### Nightly Voice Optimizer (`nightly-tts-train.yml`)

Targets `orin-nano`. Removes deprecated `nightly_tts_trainer.py`. Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`. Configures a sudoers rule allowing `maynard` passwordless `systemctl` control over `gpt-sovits-backend` and `raphael-tts` only. Installs a **oneshot** systemd service (`raphael-tts-nightly-train.service`) with CUDA `LD_LIBRARY_PATH` set for aarch64. Enables a **03:00 AM daily timer** (`raphael-tts-nightly-train.timer`).

---

## 4. How It's Wired Together

### Playbook → Node Mapping

| Playbook | Target Host |
|----------|-------------|
| `deploy_raphael_tts_alpine.yml` | `pi4-worker-01` |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` |
| `deploy-orin-kokoro.yml` | `agx-orin` |
| `finetune-gpt-sovits.yml` | `orin-nano` |
| `nightly-tts-train.yml` | `orin-nano` |

### Key Ports

- **8880** — Kokoro-82M ONNX TTS on `orin-nano`
- **9880** — GPT-SoVITS backend on `orin-nano`

### Systemd Units (orin-nano)

- **`raphael-tts`** — main TTS inference service
- **`gpt-sovits-backend`** — GPT-SoVITS inference backend
- **`raphael-tts-nightly-train.service`** — oneshot voice optimizer (03:00 AM daily via timer)

### Data Flow

1. **Reference extraction** (`extract_ref.sh` on Alpine) pulls and normalizes audio from YouTube → clean WAV reference.
2. **Synthesis** — text is phonemized via `espeak-ng`, fed through the Piper ONNX model (CPU on Alpine, GPU on Ubuntu), and returned as audio.
3. **Fine-tuning** — verified clips are isolated, prepped, and used to fine-tune GPT-SoVITS weights on `orin-nano`. Services are stopped during training to free memory, then restarted with updated weights.
4. **Nightly optimization** — the autonomous optimizer runs at 03:00 AM, restarting services as needed via passwordless sudo.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 10:31 PM EST.*
