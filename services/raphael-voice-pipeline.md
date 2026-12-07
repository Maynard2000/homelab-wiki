# Raphael Voice Pipeline – End-to-End Voice Orchestration

## Overview

The Raphael Voice Pipeline is a multi-node, Ansible-driven system that trains, fine-tunes, exports, and deploys a custom neural TTS (text-to-speech) voice for the homelab assistant. It leverages the **Piper** TTS framework and **ONNX Runtime** to produce speech synthesis across heterogeneous hardware—Raspberry Pi 4, Lenovo ThinkPad P53, a z170n workstation with GTX 1080 Ti, and an NVIDIA AGX Orin. The pipeline is fully automated via Ansible playbooks stored in `homelab-iac`.

---

## 1. What Is Installed & Configured

| Component | Location | Host(s) | Purpose |
|-----------|----------|---------|---------|
| Piper voice model (`en_US-amy-medium.onnx` + `.json`) | `/opt/piper/voices/` or `/opt/raphael-tts/models/` | pi4-worker-01, thinkpad-p53 | Base ONNX neural voice model downloaded from HuggingFace (`rhasppy/piper-voices`) |
| Fine-tuned `raphael.onnx` + `raphael.onnx.json` | `/opt/raphael-multimodal/tts/voices/` | agx-orin | Custom-trained voice exported from Lightning checkpoint |
| TTS HTTP server (`server.py`) | `/opt/piper/server.py` | thinkpad-p53, pi4-worker-01 | Python HTTP API serving synthesized audio on port **8880** |
| Synthesis wrapper (`raphael_speak.py`) | `/opt/raphael-tts/scripts/` | pi4-worker-01 | CLI script for on-device text-to-speech |
| Reference audio extractor (`extract_ref.sh`) | `/opt/raphael-tts/scripts/` | pi4-worker-01 | Pulls and cleans a reference voice clip from YouTube |
| Training pipeline | `/opt/raphael-train/` | z170n | Fine-tunes the voice model on a GPU (GTX 1080 Ti) |
| Systemd unit `raphael-tts` | Managed via Ansible | agx-orin, pi4-worker-01, thinkpad-p53 | Keeps the TTS service running |
| Python venv (`onnxruntime-gpu`, `numpy`) | `/opt/piper/venv/` | thinkpad-p53 | GPU-accelerated inference environment |
| Training venv | `/opt/raphael-train/.venv/` | z170n | Isolated Python environment for model training |

---

## 2. What Each Service/Component Does

### TTS HTTP Server (`server.py`)

A lightweight Python server using `ThreadingHTTPServer` that loads the ONNX model into memory at startup. It accepts text input, converts it to phoneme IDs via **espeak-ng**, runs inference through **onnxruntime** (with CUDA GPU acceleration when available, falling back to CPU), and returns raw PCM audio. A `/health` endpoint is exposed on **port 8880** for readiness checks. The model path and config path are hardcoded to `/opt/piper/voices/en_US-amy-medium.onnx` and its companion `.json` config.

### Synthesis Wrapper (`raphael_speak.py`)

A command-line script deployed to Alpine-based nodes (pi4-worker-01) that invokes the ONNX model directly for local text-to-speech without requiring the HTTP server. It uses the same espeak-ng → phoneme ID → ONNX inference chain.

### Reference Audio Extractor (`extract_ref.sh`)

A bash script that uses `yt-dlp` to download a specific time section (`09:52–10:11`) from a YouTube video, then applies ffmpeg post-processing: highpass at 120 Hz, lowpass at 8 kHz, and loudness normalization (`loudnorm=I=-16:TP=-1.0:LRA=11`). The output is a clean mono WAV at 22050 Hz saved to `/opt/raphael-tts/refs/raphael_ref_predator.wav`. This clip serves as the voice reference for fine-tuning.

### Training Pipeline (z170n)

Deployed via `deploy_raphael_train_z170n.yml`, this sets up an isolated Python venv at `/opt/raphael-train/.venv/` and downloads a pre-trained Lightning checkpoint (`epoch=1999-step=164000.ckpt`) from HuggingFace (`rhasppy/piper-checkpoints`). The raw dataset is staged at `/tmp/raw_dataset.zip`. The GTX 1080 Ti provides CUDA-accelerated training.

### Model Export & Migration (`migrate-raphael-voice.yml`)

This playbook handles the full lifecycle from checkpoint to production:

1. **Export** – Finds the newest `.ckpt` file on thinkpad-p53, runs `piper.train.export_onnx` to convert it to `raphael.onnx`, and pairs it with the training config as `raphael.onnx.json`.
2. **Fetch** – Pulls the exported files to the Ansible control node at `/tmp/raphael-voice/`.
3. **Deploy** – Copies the fine-tuned model to agx-orin at `/opt/raphael-multimodal/tts/voices/`, restarts the `raphael-tts` systemd service, and verifies health via `http://localhost:8880/health` (retries 5× with 1-second delay).
4. **Retire** – Stops and disables the legacy `raphael-tts` service on thinkpad-p53 and pi4-worker-01.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbook Map

| Playbook | Target Host(s) | Role |
|----------|---------------|------|
| `deploy_raphael_tts_alpine.yml` | pi4-worker-01 | Installs native Alpine packages (`py3-onnxruntime`, `espeak-ng`, `ffmpeg`, `yt-dlp`), creates directory structure, downloads voice model, deploys `extract_ref.sh` and `raphael_speak.py` |
| `deploy_raphael_tts_ubuntu.yml` | thinkpad-p53 | Installs apt dependencies, creates Python venv with `onnxruntime-gpu`, downloads voice model, deploys `server.py` HTTP server |
| `deploy_raphael_train_z170n.yml` | z170n | Sets up training venv, downloads Lightning checkpoint and raw dataset |
| `migrate-raphael-voice.yml` | thinkpad-p53 → agx-orin | Exports fine-tuned ONNX, deploys to AGX Orin, retires legacy services |
| `deploy_tts.yml` | pi4-worker-01 | Quick-update: rewrites `server.py` in-place and restarts the service |

### Data Flow

```
YouTube Reference Clip
        │
        ▼ (extract_ref.sh)
/opt/raphael-tts/refs/raphael_ref_predator.wav
        │
        ▼ (training on z170n)
Lightning .ckpt (epoch=1999)
        │
        ▼ (export_onnx on thinkpad-p53)
raphael.onnx + raphael.onnx.json
        │
        ▼ (migrate-raphael-voice.yml)
/opt/raphael-multimodal/tts/voices/ on agx-orin
        │
        ▼ (systemd restart + health check)
Production TTS on port 8880
```

### Ports & Service Management

- **Port 8880** – TTS HTTP endpoint on all nodes running `server.py`. The `/health` path returns JSON status for readiness verification.
- **Systemd unit `raphael-tts`** – Manages the server process lifecycle. Ansible uses `ansible.builtin.systemd` to restart after model updates and to stop/disable on retired nodes.
- **Privilege escalation** – Alpine nodes use `doas` (with `sudo` fallback); Ubuntu nodes use `become: true` (sudo).

### Package Strategy by OS

| OS | Node | Package Manager | Key Packages |
|----|------|----------------|--------------|
| Alpine | pi4-worker-01 | `apk` | `py3-onnxruntime`, `py3-numpy`, `espeak-ng`, `ffmpeg`, `yt-dlp` |
| Ubuntu | thinkpad-p53 | `apt` + `pip` (venv) | `python3`, `espeak-ng`, `ffmpeg`, `onnxruntime-gpu`, `numpy` |

The Alpine deployment uses native `apk` packages to avoid C++ compilation on the Pi's ARM CPU, while Ubuntu leverages a Python venv for GPU-accelerated `onnxruntime-gpu` on the ThinkPad's discrete GPU.

### URL Encoding Convention

All external download URLs (HuggingFace models, YouTube references) are stored as **base64-encoded strings** in playbook variables (e.g., `onnx_url_b64`, `yt_url_b64`). This prevents clipboard/terminal path stripping during copy-paste operations and keeps playbooks self-contained without external variable files.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 03:26 AM EST.*
