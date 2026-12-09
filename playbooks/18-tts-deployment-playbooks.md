# TTS Deployment Playbooks

## Overview

The homelab runs a multi-tier text-to-speech stack across three nodes: an **Alpine-based worker** (`pi4-worker-01`) for lightweight ONNX inference, an **Ubuntu compute node** (`thinkpad-p53`) for GPU-accelerated Piper synthesis, and an **NVIDIA Orin Nano** (`orin-nano`) for Kokoro-82M ONNX TTS and GPT-SoVITS fine-tuning. All deployments are driven by Ansible playbooks in `homelab-iac/playbooks/`.

---

## 1. Node Inventory

| Node | Role |
|------|------|
| `pi4-worker-01` | Alpine native Piper ONNX TTS |
| `thinkpad-p53` | Ubuntu GPU-accelerated Piper server |
| `orin-nano` | Kokoro-82M TTS + GPT-SoVITS fine-tune |

> **Note:** IP addresses for these nodes are not present in the provided canonical files.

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

Installs `ffmpeg`, `yt-dlp`, `espeak-ng`, `py3-onnxruntime`, `py3-numpy`, and `curl` via `apk`. Downloads the **en_US-amy-medium** Piper voice model (`.onnx` + `.onnx.json`) from HuggingFace. Creates a directory tree at `/opt/raphael-tts/` with subdirectories for models, refs, output, and scripts. Deploys:

- **`extract_ref.sh`** — pulls a reference audio clip from a YouTube video (specific timestamp range), normalizes it with `ffmpeg` (highpass/lowpass/loudnorm), and saves a clean WAV reference.
- **`raphael_speak.py`** — native ONNX Runtime + espeak-ng synthesis wrapper for on-device speech generation.

Removes any legacy glibc Piper tarball directory (`/opt/raphael-tts/bin`) if present.

### Ubuntu GPU Piper Server (`deploy_raphael_tts_ubuntu.yml`)

Installs system dependencies via `apt` (`ffmpeg`, `yt-dlp`, `python3-venv`, `espeak-ng`). Creates a Python virtualenv at `/opt/piper/venv` with `numpy` and `onnxruntime-gpu`. Downloads the same en_US-amy-medium model into `/opt/piper/voices/`. Deploys **`server.py`** — a `ThreadingHTTPServer` that loads the ONNX model with `CUDAExecutionProvider` (falling back to CPU), converts text to phoneme IDs via `espeak-ng --ipa=3`, runs inference, and serves WAV audio over HTTP.

### Kokoro-82M ONNX TTS (`deploy-orin-kokoro.yml`)

Deploys Kokoro-82M ONNX TTS on `orin-nano` under `/opt/raphael-multimodal/tts/kokoro`. Installs `kokoro-onnx` and `soundfile` into the multimodal venv at `/opt/raphael-multimodal/venv`. Downloads the Kokoro-82M model and voices bundle from GitHub. Serves on **port 8880**.

### GPT-SoVITS Fine-Tuning (`finetune-gpt-sovits.yml`)

Stops `raphael-tts` and `gpt-sovits-backend` services to free Orin Nano unified memory. Copies `run_sage_finetune.py` to `/opt/raphael-tts-dataset/train_sage/`. Runs dataset prep and FP32 fine-tuning (SoVITS + GPT) asynchronously (30-minute timeout, 15-second poll). Restarts both services and waits for GPT-SoVITS backend port **9880** to open (120-second timeout).

### Nightly Voice Optimizer (`nightly-tts-train.yml`)

Deploys `autonomous_voice_optimizer.py` to `orin-nano`. Removes the deprecated `nightly_tts_trainer.py`. Configures a sudoers rule allowing `maynard` passwordless `systemctl` control of `gpt-sovits-backend` and `raphael-tts` only. Installs a **oneshot** systemd service (`raphael-tts-nightly-train.service`) triggered daily at **03:00 AM** via `raphael-tts-nightly-train.timer`.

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

### Key Ports

- **8880** — Kokoro-82M TTS HTTP endpoint on `orin-nano`
- **9880** — GPT-SoVITS backend on `orin-nano`

### Systemd Units on `orin-nano`

- `raphael-tts` — main TTS inference service
- `gpt-sovits-backend` — GPT-SoVITS inference backend
- `raphael-tts-nightly-train.service` — oneshot voice optimizer (timer-triggered at 03:00)
- `raphael-tts-nightly-train.timer` — daily activation timer

### Data Flow

1. **Model download** — Base64-encoded HuggingFace URLs are decoded at runtime and fetched via `curl` to avoid clipboard/terminal path stripping.
2. **Reference extraction** — `yt-dlp` pulls audio from YouTube, `ffmpeg` normalizes it to a clean reference WAV.
3. **Inference** — Text → espeak-ng phoneme IDs → ONNX Runtime session → WAV output. GPU nodes use `CUDAExecutionProvider`; Alpine uses CPU-only `py3-onnxruntime`.
4. **Fine-tuning cycle** — Nightly optimizer runs at 03:00, stops services, trains on verified clips, restarts services with updated weights, and health-checks port 9880.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 03:12 AM EST.*
