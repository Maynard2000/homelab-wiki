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
- Runs inference and returns audio as a WAV response over HTTP.

### GPT-SoVITS Deployment (`deploy-gpt-sovits.yml`)

Targets `orin-nano`. Installs build tools (`cmake`, `build-essential`, `git-lfs`), audio libraries (`ffmpeg`, `sox`, `libsox-fmt-all`), and CUDA 12.6 libraries (`cuda-libraries-12-6`, `libcudnn9-cuda-12`, `cuda-cupti-12-6`). Clones the GPT-SoVITS repo from GitHub, sets up a Python venv at `/opt/gpt-sovits/venv`, and installs Jetson-specific wheels for ARM64 CUDA compatibility. Registers a `gpt-sovits-backend.service` systemd unit listening on port **9880**.

### Fine-Tuning Pipeline (`finetune-gpt-sovits.yml`)

Stops both `raphael-tts` and `gpt-sovits-backend` to free the Orin Nano's unified memory. Copies `run_sage_finetune.py` into `/opt/raphael-tts-dataset/train_sage/`, then runs dataset preparation and FP32 fine-tuning (SoVITS + GPT stages) asynchronously (up to 1800 s). After training completes, restarts both services and waits for port 9880 to open (120 s timeout).

### Nightly Voice Optimizer (`nightly-tts-train.yml`)

Deploys `autonomous_voice_optimizer.py` to `orin-nano` and registers a **systemd oneshot service** (`raphael-tts-nightly-train.service`) triggered daily at **03:00 AM** via `raphael-tts-nightly-train.timer`. Grants `maynard` passwordless `systemctl` control over only the two TTS services via a scoped sudoers drop-in at `/etc/sudoers.d/raphael-tts-train`. The optimizer script can stop inference, retrain, and restart services autonomously.

### Removal Playbook (`remove-gpt-sovits.yml`)

A rollback playbook that restores Kokoro TTS from a backup (`server.py.kokoro.bak`), stops and disables `gpt-sovits-backend`, `raphael-tts-nightly-train.service`, and `raphael-tts-nightly-train.timer`, then removes `/opt/gpt-sovits` and `/opt/raphael-tts-dataset`.

---

## 4. How It Is Wired Together

### Data Flow

```
Text Input
  → espeak-ng (phoneme IDs)
    → ONNX Runtime (Piper or Kokoro model)
      → WAV audio output
```

- **`worker-01`** runs inference locally via `raphael_speak.py` (no HTTP server).
- **`thinkpad-p53`** exposes an HTTP endpoint; clients POST text and receive WAV.
- **`orin-nano`** runs Kokoro-82M on port **8880** and GPT-SoVITS on port **9880** as separate systemd services.

### Systemd Units on `orin-nano`

| Unit | Type | Purpose |
|------|------|---------|
| `raphael-tts` | service | Kokoro-82M inference (port 8880) |
| `gpt-sovits-backend` | service | GPT-SoVITS inference (port 9880) |
| `raphael-tts-nightly-train.service` | oneshot | Nightly retraining |
| `raphael-tts-nightly-train.timer` | timer | Triggers nightly train at 03:00 |

### Key Paths

- `/opt/raphael-tts/` — Alpine TTS root (models, refs, output, scripts)
- `/opt/piper/` — Ubuntu GPU Piper root (venv, voices, server.py)
- `/opt/raphael-multimodal/tts/` — Orin Nano Kokoro TTS root
- `/opt/gpt-sovits/` — GPT-SoVITS engine + venv
- `/opt/raphael-tts-dataset/train_sage/` — Training data and scripts

### Playbook Execution Order

1. `deploy_raphael_tts_alpine.yml` → worker nodes
2. `deploy_raphael_tts_ubuntu.yml` → `thinkpad-p53`
3. `deploy-gpt-sovits.yml` → `orin-nano`
4. `finetune-gpt-sovits.yml` → `orin-nano` (manual trigger)
5. `nightly-tts-train.yml` → `orin-nano` (automated daily)
6. `remove-gpt-sovits.yml` → rollback if needed

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 06:01 AM EST.*
