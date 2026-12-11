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

Targets `orin-nano`. Installs build tools (`git`, `git-lfs`, `cmake`, `build-essential`), audio libraries (`ffmpeg`, `sox`, `libsox-fmt-all`), and CUDA 12.6 libraries (`cuda-libraries-12-6`, `libcudnn9-cuda-12`, `cuda-cupti-12-6`). Clones the GPT-SoVITS repo from GitHub (`RVC-Boss/GPT-SoVITS`) into `/opt/gpt-sovits/`, creates a Python venv, and installs Jetson-specific wheels from `nicolofranceschi/jetson-wheels` (jp6-cu126 release). Registers a `gpt-sovits-backend.service` systemd unit listening on port **9880**.

### GPT-SoVITS Fine-Tuning (`finetune-gpt-sovits.yml`)

Stops both `raphael-tts` and `gpt-sovits-backend` to free the Orin Nano's unified memory. Copies `run_sage_finetune.py` into `/opt/raphael-tts-dataset/train_sage/`, then runs dataset preparation and FP32 fine-tuning (SoVITS + GPT stages) asynchronously (up to 1800s). After training, restarts both services and waits for port 9880 to confirm the backend is healthy.

### Nightly Voice Optimizer (`nightly-tts-train.yml`)

Deploys `autonomous_voice_optimizer.py` to `orin-nano` and installs a **systemd oneshot service** (`raphael-tts-nightly-train.service`) triggered daily at **03:00 AM** via `raphael-tts-nightly-train.timer`. The optimizer autonomously fine-tunes voice quality overnight. A sudoers rule (`/etc/sudoers.d/raphael-tts-train`) grants the `maynard` user passwordless `systemctl` control over only the two TTS services.

### GPT-SoVITS Removal (`remove-gpt-sovits.yml`)

A rollback playbook that restores Kokoro TTS as the primary engine. It:

- Restores `server.py` from a `.kokoro.bak` backup.
- Stops and disables `gpt-sovits-backend.service`, `raphael-tts-nightly-train.service`, and `raphael-tts-nightly-train.timer`.
- Removes `/opt/gpt-sovits` and `/opt/raphael-tts-dataset` directories.

---

## 4. How It Is Wired Together

### Deployment Flow

```
homelab-iac/playbooks/
├── deploy_raphael_tts_alpine.yml   → worker-01 (Alpine, native ONNX)
├── deploy_raphael_tts_ubuntu.yml   → thinkpad-p53 (Ubuntu, GPU ONNX)
├── deploy-gpt-sovits.yml           → orin-nano (192.168.1.116)
├── finetune-gpt-sovits.yml         → orin-nano (fine-tune run)
├── nightly-tts-train.yml           → orin-nano (03:00 timer)
└── remove-gpt-sovits.yml           → orin-nano (rollback)
```

### Key Ports & Services on `orin-nano` (`192.168.1.116`)

- **Port 8880** — Kokoro-82M ONNX TTS server (`raphael-tts.service`)
- **Port 9880** — GPT-SoVITS backend (`gpt-sovits-backend.service`)
- **Timer** — `raphael-tts-nightly-train.timer` fires at 03:00 daily

### Data Flow

1. **Text input** arrives at the TTS HTTP server (Alpine native, Ubuntu GPU, or Orin).
2. **Phonemization** via `espeak-ng` converts text to IPA phoneme IDs.
3. **ONNX inference** runs on CPU (Alpine) or GPU (Ubuntu/Orin) using the voice model.
4. **Audio output** is returned as WAV.
5. On `orin-nano`, the nightly optimizer can **retrain** the voice model overnight, improving quality autonomously.

### Directory Layout (per node)

| Path | Purpose |
|------|---------|
| `/opt/raphael-tts/` | Models, refs, output, scripts |
| `/opt/piper/` | Ubuntu GPU server + venv |
| `/opt/gpt-sovits/` | GPT-SoVITS engine + venv |
| `/opt/raphael-tts-dataset/` | Training data & fine-tune scripts |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 09:45 AM EST.*
