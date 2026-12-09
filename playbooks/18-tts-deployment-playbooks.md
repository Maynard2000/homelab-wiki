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
- **`raphael_speak.py`** — native ONNX Runtime + espeak-ng synthesis wrapper for on-device speech generation without GPU.

### Ubuntu GPU Piper Server (`deploy_raphael_tts_ubuntu.yml`)

Installs system dependencies via `apt`, creates a Python virtualenv at `/opt/piper/venv` with `onnxruntime-gpu` and `numpy`. Downloads the same **en_US-amy-medium** voice model into `/opt/piper/voices/`. Deploys a **`server.py`** HTTP server that:

- Loads the ONNX model with `CUDAExecutionProvider` (falls back to CPU).
- Uses `espeak-ng --ipa=3` for phoneme ID mapping.
- Serves synthesized audio over HTTP via `ThreadingHTTPServer`.

### Kokoro-82M ONNX TTS (`deploy-orin-kokoro.yml`)

Targets `agx-orin`. Creates `/opt/raphael-multimodal/tts/kokoro/`, installs `kokoro-onnx` and `soundfile` into the multimodal venv, and downloads the Kokoro-82M ONNX model bundle from GitHub. Serves TTS on **port 8880**.

### GPT-SoVITS Fine-Tuning (`finetune-gpt-sovits.yml`)

Stops `raphael-tts` and `gpt-sovits-backend` systemd services to free unified memory. Runs `run_sage_finetune.py` (async, 1800s timeout) for FP32 dataset prep and fine-tuning. Restarts both services and waits for port **9880** to open.

### Nightly Voice Optimizer (`nightly-tts-train.yml`)

Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`. Configures a **systemd oneshot service** (`raphael-tts-nightly-train.service`) triggered daily at **03:00 AM** via timer. Grants `maynard` passwordless `systemctl` control over `gpt-sovits-backend` and `raphael-tts` only (via `/etc/sudoers.d/raphael-tts-train`).

---

## 4. How It's Wired Together

### Directory Layout

| Node | Key Paths |
|------|-----------|
| `pi4-worker-01` | `/opt/raphael-tts/{models,refs,output,scripts}` |
| `thinkpad-p53` | `/opt/raphael-tts/` + `/opt/piper/{voices,venv}` |
| `orin-nano` | `/opt/raphael-multimodal/tts/kokoro/` + `/opt/raphael-tts-dataset/train_sage/` |

### Systemd Units (orin-nano)

- **`raphael-tts`** — Kokoro-82M inference service (port 8880)
- **`gpt-sovits-backend`** — GPT-SoVITS inference (port 9880)
- **`raphael-tts-nightly-train.service`** — oneshot voice optimizer, timer at 03:00 daily

### Data Flow

1. **Reference extraction** (`extract_ref.sh` on Alpine) pulls and normalizes audio clips for voice cloning.
2. **Piper synthesis** runs on both Alpine (CPU-only ONNX) and Ubuntu (CUDA-accelerated), using the same voice model.
3. **Kokoro-82M** on Orin provides higher-quality TTS via port 8880.
4. **GPT-SoVITS** fine-tuning on Orin improves voice quality nightly; the optimizer restarts inference services with updated weights.

### Deployment Commands

```bash
# Alpine worker
ansible-playbook playbooks/deploy_raphael_tts_alpine.yml -e target_worker=pi4-worker-01

# Ubuntu GPU node
ansible-playbook playbooks/deploy_raphael_tts_ubuntu.yml -e target_worker=thinkpad-p53

# Orin Nano Kokoro
ansible-playbook playbooks/deploy-orin-kokoro.yml

# GPT-SoVITS fine-tune
ansible-playbook playbooks/finetune-gpt-sovits.yml

# Nightly optimizer
ansible-playbook playbooks/nightly-tts-train.yml

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 06:45 PM EST.*
