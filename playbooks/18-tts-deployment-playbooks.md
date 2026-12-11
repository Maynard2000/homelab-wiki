# TTS Deployment Playbooks

## Overview

The homelab runs a multi-tier text-to-speech stack across three nodes, each serving a distinct role: lightweight ONNX inference on Alpine, GPU-accelerated synthesis on Ubuntu, and high-fidelity Kokoro-82M plus GPT-SoVITS fine-tuning on an NVIDIA AGX Orin. All deployments are driven by Ansible playbooks in `homelab-iac/playbooks/`.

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

Installs system packages via `apt` (`ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`). Creates a Python virtualenv at `/opt/piper/venv` with `numpy` and `onnxruntime-gpu`. Downloads the same **en_US-amy-medium** voice model into `/opt/piper/voices/`. Deploys a **`server.py`** — a `ThreadingHTTPServer` that loads the ONNX model with `CUDAExecutionProvider` (falling back to CPU), tokenizes text via `espeak-ng --ipa=3`, runs inference, and returns audio. This provides a GPU-accelerated TTS endpoint accessible over the network.

### Kokoro-82M TTS (`deploy-orin-kokoro.yml`)

Targets `agx-orin`. Creates `/opt/raphael-multimodal/tts/kokoro/`, installs `kokoro-onnx` and `soundfile` into the multimodal venv at `/opt/raphael-multimodal/venv`, and downloads the Kokoro-82M ONNX model and voices bundle from GitHub. Serves TTS on **port 8880**.

### GPT-SoVITS Fine-Tuning (`finetune-gpt-sovits.yml`)

Targets `orin-nano`. Stops the `raphael-tts` and `gpt-sovits-backend` systemd services to free unified memory. Ensures a training directory at `/opt/raphael-tts-dataset/train_sage/`, copies `run_sage_finetune.py` from the repo, and runs FP32 fine-tuning (SoVITS + GPT) asynchronously (up to 1800s, polling every 15s). Sets `LD_LIBRARY_PATH` for CUDA 12.6 aarch64 libraries. After training, restarts both backend services and waits for port **9880** to open (120s timeout).

### Nightly Voice Optimizer (`nightly-tts-train.yml`)

Targets `orin-nano`. Removes the deprecated `nightly_tts_trainer.py` and deploys `autonomous_voice_optimizer.py` to the training directory. Configures a sudoers rule (`/etc/sudoers.d/raphael-tts-train`) allowing user `maynard` passwordless `systemctl` control of `gpt-sovits-backend` and `raphael-tts` only. Installs a **oneshot** systemd service (`raphael-tts-nightly-train.service`) that runs the optimizer script, paired with a **timer** that fires daily at **03:00 AM**.

---

## 4. How It Is Deployed and Wired Together

### Playbook Execution

All playbooks live in `homelab-iac/playbooks/` and are invoked via `ansible-playbook` against the homelab inventory (`inventory.ini`). The Alpine and Ubuntu playbooks accept a `target_worker` variable (defaulting to `worker-01` and `thinkpad-p53` respectively), allowing flexible targeting.

### Data Flow

1. **Model download** — Base64-encoded HuggingFace URLs are decoded at runtime and fetched via `curl` with `creates:` guards to ensure idempotency.
2. **Reference audio** — `extract_ref.sh` uses `yt-dlp` to pull a specific YouTube segment, then `ffmpeg` normalizes it to 22050 Hz mono WAV for use as a voice cloning reference.
3. **Synthesis** — `raphael_speak.py` (Alpine) and `server.py` (Ubuntu) both use `espeak-ng` for phoneme tokenization and ONNX Runtime for model inference. The Ubuntu variant leverages CUDA for faster generation.
4. **Fine-tuning pipeline** — The Orin Nano runs GPT-SoVITS fine-tuning against verified clips, then restarts the inference backends with updated weights. The nightly optimizer repeats this autonomously at 03:00.

### Systemd Units (orin-nano)

| Unit | Type | Purpose |
|------|------|---------|
| `raphael-tts` | service | Kokoro-82M inference (port 8880) |
| `gpt-sovits-backend` | service | GPT-SoVITS inference (port 9880) |
| `raphael-tts-nightly-train` | oneshot | Nightly voice optimizer |
| `raphael-tts-nightly-train.timer` | timer | Triggers optimizer at 03:00 daily |

### Key Paths

- `/opt/raphael-tts/` — Alpine & Ubuntu TTS root (models, refs, output, scripts)
- `/opt/piper/` — Ubuntu GPU Piper venv, voices, and server
- `/opt/raphael-multimodal/` — Orin Kokoro-82M venv and models
- `/opt/raphael-tts-dataset/` — Orin training data and fine-tuning scripts
- `/opt/gpt-sovits/venv` — GPT-SoVITS Python environment

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 09:14 PM EST.*
