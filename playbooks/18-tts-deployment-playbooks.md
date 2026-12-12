# TTS Deployment Playbooks

## Overview

The homelab runs a multi-tier text-to-speech stack across three nodes, each serving a distinct role: lightweight ONNX inference on Alpine, GPU-accelerated synthesis on Ubuntu, and high-fidelity Kokoro-82M plus GPT-SoVITS fine-tuning on an NVIDIA AGX Orin. All deployments are driven by Ansible playbooks in `homelab-iac/playbooks/`.

> **⚠️ Pruning Note:** The nightly voice optimizer (`raphael-tts-nightly-train.timer`), GPT-SoVITS backend (`gpt-sovits-backend.service`), and associated directories (`/opt/gpt-sovits`, `/opt/raphael-tts-dataset`) have been **removed** from `orin-nano` via `lab-runner/playbooks/remove-gpt-sovits.yml`. The Kokoro TTS `server.py` has been restored from its `.kokoro.bak` backup. GPT-SoVITS fine-tuning and nightly training are no longer active on this node.

---

## 1. Node Inventory

| Node | Role |
|------|------|
| `worker-01` | Alpine native Piper ONNX TTS |
| `thinkpad-p53` | Ubuntu GPU-accelerated Piper server |
| `orin-nano` (`192.168.1.116`) | Kokoro-82M ONNX TTS (port 8880) |

---

## 2. What Is Installed and Configured

| Component | Node | Port |
|-----------|------|------|
| Piper ONNX TTS (native Alpine) | `worker-01` | — (CLI only) |
| Piper TTS HTTP Server (GPU) | `thinkpad-p53` | — |
| Kokoro-82M ONNX TTS | `orin-nano` (`192.168.1.116`) | 8880 |

**Removed (no longer deployed):**

- ~~GPT-SoVITS backend~~ (port 9880) — stopped, disabled, and removed
- ~~Nightly voice optimizer~~ (`raphael-tts-nightly-train.timer`) — stopped, disabled, and removed
- ~~`/opt/gpt-sovits`~~ and ~~`/opt/raphael-tts-dataset`~~ — directories deleted

---

## 3. What Each Service Does in Plain English

### Alpine Native Piper TTS (`deploy_raphael_tts_alpine.yml`)

Installs `ffmpeg`, `yt-dlp`, `espeak-ng`, `py3-onnxruntime`, `py3-numpy`, `curl`, `bash`, and `python3` via `apk`. Downloads the **en_US-amy-medium** Piper voice model (`.onnx` + `.onnx.json`) from HuggingFace. Creates a directory tree at `/opt/raphael-tts/` with subdirectories for models, refs, output, and scripts. Deploys:

- **`extract_ref.sh`** — pulls a reference audio clip from a YouTube video (specific timestamp range), normalizes it with `ffmpeg` (highpass/lowpass/loudnorm), and saves a clean WAV reference.
- **`raphael_speak.py`** — native ONNX Runtime + espeak-ng synthesis wrapper that converts text to speech using the downloaded model.

No systemd service is created; this is a CLI-driven, on-demand synthesis tool.

### Ubuntu GPU Piper Server (`deploy_raphael_tts_ubuntu.yml`)

Installs system dependencies via `apt` (`ffmpeg`, `yt-dlp`, `python3`, `python3-venv`, `python3-pip`, `espeak-ng`, `curl`). Creates a Python virtual environment at `/opt/piper/venv` and installs `numpy` and `onnxruntime-gpu`. Downloads the same **en_US-amy-medium** voice model into `/opt/piper/voices/`. Deploys a **`server.py`** HTTP server that:

- Loads the ONNX model with `CUDAExecutionProvider` (GPU) falling back to `CPUExecutionProvider`
- Converts text → phoneme IDs via `espeak-ng --ipa=3`
- Runs ONNX inference and returns synthesized audio over HTTP

This provides a network-accessible TTS endpoint on the Ubuntu node with GPU acceleration.

### Kokoro-82M TTS (`orin-nano`)

The Orin Nano runs Kokoro-82M ONNX TTS on **port 8880** via a `server.py` managed by the `raphael-tts` systemd service. This was the original TTS engine before GPT-SoVITS was layered on top. After the GPT-SoVITS removal playbook ran, the original Kokoro `server.py` was restored from `server.py.kokoro.bak`, returning the node to its baseline Kokoro-only configuration.

---

## 4. How It Is Deployed and Wired Together

### Playbook Inventory

| Playbook | Target | Purpose |
|----------|--------|---------|
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Native Alpine Piper CLI setup |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | GPU Piper HTTP server |
| `deploy-gpt-sovits.yml` | `orin-nano` | ~~GPT-SoVITS engine~~ (removed) |
| `finetune-gpt-sovits.yml` | `orin-nano` | ~~Fine-tuning pipeline~~ (removed) |
| `nightly-tts-train.yml` | `orin-nano` | ~~Nightly optimizer timer~~ (removed) |
| `remove-gpt-sovits.yml` | `orin-nano` | Rollback: restore Kokoro, remove GPT-SoVITS |

### Data Flow

1. **Text input** arrives at the Ubuntu GPU server (`thinkpad-p53`) or directly to `orin-nano:8880` (Kokoro).
2. **Phonemization** uses `espeak-ng` to convert text to IPA phoneme IDs.
3. **ONNX inference** runs the voice model (Piper or Kokoro) to produce audio waveforms.
4. **Audio output** is returned as WAV data over HTTP or written to disk.

### Systemd Units (Active)

- **`raphael-tts`** on `orin-nano` — Kokoro-82M server on port 8880

### Systemd Units (Removed)

- **`gpt-sovits-backend`** — was on port 9880
- **`raphael-tts-nightly-train.service`** / **`.timer`** — was a 03:00 AM daily oneshot

### Key Paths

- `/opt/raphael-tts/` — Alpine and Ubuntu TTS root (models, refs, output, scripts)
- `/opt/piper/` — Ubuntu GPU Piper venv, voices, and `server.py`
- `/opt/raphael-multimodal/tts/` — Orin Nano Kokoro TTS directory (contains `server.py` and `server.py.kokoro.bak`)

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | The core capability — converting written text into spoken audio across all three nodes |
| **ONNX** | Open Neural Network Exchange | An open format for ML models; all TTS engines here use `.onnx` files for portable, hardware-agnostic inference |
| **GPU** | Graphics Processing Unit | Accelerates ONNX inference via CUDA; used on `thinkpad-p53` and `orin-nano` for faster synthesis |
| **CLI** | Command-Line Interface | The Alpine Piper deployment is CLI-only (no HTTP server), invoked manually or by scripts |
| **HTTP** | Hypertext Transfer Protocol | The Ubuntu and Orin nodes expose TTS as HTTP endpoints for network access |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 04:04 PM EST.*
