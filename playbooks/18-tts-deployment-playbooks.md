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

Installs system dependencies via `apt` (`ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`). Creates a Python virtual environment at `/opt/piper/venv` and installs `numpy` and `onnxruntime-gpu`. Downloads the same en_US-amy-medium voice model into `/opt/piper/voices/`. Deploys a **`server.py`** — a `ThreadingHTTPServer` that loads the ONNX model with `CUDAExecutionProvider` (falling back to CPU), converts text to phoneme IDs via `espeak-ng --ipa=3`, runs GPU inference, and returns WAV audio over HTTP.

### GPT-SoVITS Deployment (`deploy-gpt-sovits.yml`)

Targets `orin-nano`. Installs build tools (`git`, `git-lfs`, `cmake`, `build-essential`), audio libraries (`ffmpeg`, `sox`, `libsox-fmt-all`), and CUDA 12.6 libraries (`cuda-libraries-12-6`, `libcudnn9-cuda-12`, `cuda-cupti-12-6`). Clones the GPT-SoVITS repo from `RVC-Boss/GPT-SoVITS` on GitHub, creates a Python venv at `/opt/gpt-sovits/venv`, and installs Jetson-specific wheels from `nicolofranceschi/jetson-wheels` (jp6-cu126 release). Registers a `gpt-sovits-backend.service` systemd unit targeting `multi-user.target`.

### GPT-SoVITS Fine-Tuning (`finetune-gpt-sovits.yml`)

Stops `raphael-tts` and `gpt-sovits-backend` to free the Orin Nano's unified memory. Ensures a training directory at `/opt/raphael-tts-dataset/train_sage`, copies `run_sage_finetune.py` from the repo, and runs FP32 fine-tuning (SoVITS + GPT stages) with a 1800-second async timeout. After training, restarts both services and waits for port 9880 to open (120-second timeout).

### Nightly Voice Optimizer (`nightly-tts-train.yml`)

Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`. Creates a sudoers drop-in at `/etc/sudoers.d/raphael-tts-train` granting `maynard` passwordless `systemctl start/stop/restart` for `gpt-sovits-backend` and `raphael-tts` only. Installs `raphael-tts-nightly-train.service` (type `oneshot`, user `maynard`) and enables a daily timer at **03:00 AM**.

### GPT-SoVITS Removal (`remove-gpt-sovits.yml`)

A rollback playbook that restores the original Kokoro TTS `server.py` from a `.kokoro.bak` backup, stops and disables `raphael-tts-nightly-train.timer`, `raphael-tts-nightly-train.service`, and `gpt-sovits-backend.service`, and removes `/opt/gpt-sovits` and `/opt/raphael-tts-dataset`.

---

## 4. How It Is Wired Together

### Playbook → Node Mapping

| Playbook | Target Host |
|----------|-------------|
| `deploy_raphael_tts_alpine.yml` | `worker-01` (via `target_worker` var) |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` (via `target_worker` var) |
| `deploy-gpt-sovits.yml` | `orin-nano` |
| `finetune-gpt-sovits.yml` | `orin-nano` |
| `nightly-tts-train.yml` | `orin-nano` |
| `remove-gpt-sovits.yml` | `orin-nano` (`192.168.1.116`) |

### Data Flow

1. **Voice model acquisition** — All three nodes pull the en_US-amy-medium `.onnx` + `.onnx.json` from HuggingFace (URLs base64-encoded in playbook vars to prevent clipboard stripping).
2. **Reference audio** — `extract_ref.sh` on `worker-01` downloads a YouTube clip, extracts a timestamp range, and normalizes it to a 22050 Hz mono WAV for use as a voice cloning reference.
3. **Inference path** — `raphael_speak.py` (Alpine) and `server.py` (Ubuntu) both use `espeak-ng` for grapheme-to-phoneme conversion, then run ONNX Runtime inference (CPU on Alpine, CUDA on Ubuntu) to produce audio.
4. **Fine-tuning pipeline** — On `orin-nano`, `finetune-gpt-sovits.yml` stops inference services, runs `run_sage_finetune.py` against isolated clips in `/opt/raphael-tts-dataset/isolated`, then restarts services with updated weights.
5. **Nightly optimization** — The 03:00 AM timer triggers `autonomous_voice_optimizer.py`, which can autonomously restart services via the scoped sudoers rule to retrain and redeploy.

### Systemd Units on `orin-nano`

- `raphael-tts` — Kokoro-82M inference server (port 8880)
- `gpt-sovits-backend` — GPT-SoVITS inference backend (port 98

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 09:10 PM EST.*
