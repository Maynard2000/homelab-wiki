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

Installs system dependencies via `apt`, creates a Python venv at `/opt/piper/venv` with `onnxruntime-gpu` and `numpy`. Downloads the same en_US-amy-medium model into `/opt/piper/voices/`. Deploys a **`server.py`** HTTP server that:

- Loads the ONNX model with `CUDAExecutionProvider` (falls back to CPU).
- Uses `espeak-ng --ipa=3` to convert text → phoneme IDs.
- Runs inference via ONNX Runtime GPU and returns audio.

### Kokoro-82M ONNX TTS (`deploy-orin-kokoro.yml`)

Targets `agx-orin`. Creates `/opt/raphael-multimodal/tts/kokoro/`, installs `kokoro-onnx` and `soundfile` into the multimodal venv, and downloads the Kokoro-82M ONNX model + voices bundle from GitHub. Serves TTS on **port 8880**.

### GPT-SoVITS Fine-Tuning (`finetune-gpt-sovits.yml`)

Targets `orin-nano`. Stops `raphael-tts` and `gpt-sovits-backend` services to free unified memory, then runs `run_sage_finetune.py` (async, 1800s timeout) using the GPT-SoVITS venv at `/opt/gpt-sovits/venv`. After training, restarts both services and waits for port **9880** to open.

### Nightly Voice Optimizer (`nightly-tts-train.yml`)

Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/` on `orin-nano`. Installs a **systemd oneshot service** (`raphael-tts-nightly-train.service`) triggered daily at **03:00 AM** via `raphael-tts-nightly-train.timer`. Grants `maynard` passwordless `systemctl` control over `gpt-sovits-backend` and `raphael-tts` only (via `/etc/sudoers.d/raphael-tts-train`).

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

- `raphael-tts` — main TTS inference service
- `gpt-sovits-backend` — GPT-SoVITS inference backend
- `raphael-tts-nightly-train.service` — oneshot voice optimizer (timer-triggered at 03:00)

### Data Flow

1. **Voice model download** — HuggingFace (Piper) or GitHub (Kokoro) → local `/opt/` directories.
2. **Reference extraction** — `yt-dlp` + `ffmpeg` on Alpine/Ubuntu → clean WAV refs in `/opt/raphael-tts/refs/`.
3. **Fine-tuning** — `orin-nano` stops inference services, runs GPT-SoVITS training on isolated Sage clips, restarts services with new weights.
4. **Nightly optimization** — Timer fires at 03:00, `autonomous_voice_optimizer.py` runs, may restart services via sudoers rule.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 06:18 AM EST.*
