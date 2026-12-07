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

A lightweight Python server using `ThreadingHTTPServer` that loads the ONNX model into memory at startup. It accepts text input, converts it to phoneme IDs via **espeak-ng**, runs inference through **onnxruntime** (with CUDA GPU acceleration when available, falling back to CPU), and returns raw PCM audio. A `/health` endpoint is exposed on **port 8880** for readiness checks. The model path and config path are hardcoded to `/opt/piper/voices/en_US-amy-medium.onnx` and its companion `.json` file.

### Synthesis Wrapper (`raphael_speak.py`)

A command-line Python script deployed to Alpine-based nodes (pi4-worker-01). It provides a direct invocation path for text-to-speech without requiring the HTTP server, useful for lightweight or offline synthesis tasks.

### Reference Audio Extractor (`extract_ref.sh`)

A Bash script that uses `yt-dlp` to download a specific time segment (`09:52–10:11`) from a YouTube video, then applies `ffmpeg` post-processing—highpass at 120 Hz, lowpass at 8 kHz, loudness normalization to −16 LUFS, mono at 22050 Hz—to produce a clean reference clip (`raphael_ref_predator.wav`). This clip serves as the target voice for fine-tuning.

### Training Pipeline (z170n)

Deployed via `deploy_raphael_train_z170n.yml`, this playbook sets up an isolated Python virtual environment at `/opt/raphael-train/.venv/`, downloads a pre-trained Lightning checkpoint from HuggingFace (`rhasppy/piper-checkpoints`, epoch 1999, step 164000), and prepares the environment for fine-tuning on the GTX 1080 Ti.

### Voice Migration & Export (`migrate-raphael-voice.yml`)

A multi-host playbook that:
1. Finds the newest `.ckpt` file on thinkpad-p53 (excluding the base model checkpoint).
2. Exports it to ONNX format via `piper.train.export_onnx`.
3. Copies the config alongside as `raphael.onnx.json`.
4. Fetches both files to the Ansible control node (`/tmp/raphael-voice/`).
5. Deploys them to agx-orin at `/opt/raphael-multimodal/tts/voices/`.
6. Restarts the `raphael-tts` systemd service and verifies health via `http://localhost:8880/health`.
7. Retires the legacy TTS service on pi4-worker-01.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks & Execution Flow

| Playbook | Target Host(s) | Role |
|----------|----------------|------|
| `deploy_raphael_tts_alpine.yml` | pi4-worker-01 | Installs native Alpine packages (`py3-onnxruntime`, `espeak-ng`, `ffmpeg`, `yt-dlp`), creates directory structure, downloads voice model, deploys scripts |
| `deploy_raphael_tts_ubuntu.yml` | thinkpad-p53 | Installs apt dependencies, creates Python venv with `onnxruntime-gpu`, downloads model, deploys `server.py` |
| `deploy_raphael_train_z170n.yml` | z170n | Sets up training venv, downloads Lightning checkpoint |
| `migrate-raphael-voice.yml` | thinkpad-p53 → agx-orin | Exports fine-tuned checkpoint to ONNX, deploys to AGX Orin, retires legacy services |
| `deploy_tts.yml` | pi4-worker-01 | Quick-update: rewrites `server.py` in-place and restarts service |

### Port & Service Configuration

- **Port 8880**: All TTS HTTP servers listen here. The `/health` endpoint returns JSON status for readiness probes.
- **Systemd unit `raphael-tts`**: Manages the lifecycle of the TTS server process. Ansible tasks use `ansible.builtin.systemd` to restart or disable it during migrations.

### Data Flow

```
[YouTube Reference Audio]
        │
        ▼ (yt-dlp + ffmpeg)
[raphael_ref_predator.wav] ──► [Training on z170n]
                                       │
                                       ▼ (Lightning .ckpt)
                              [thinkpad-p53 export]
                                       │
                                       ▼ (piper.train.export_onnx)
                              [raphael.onnx + .json]
                                       │
                                       ▼ (Ansible copy)
                              [agx-orin /opt/raphael-multimodal/tts/voices/]
                                       │
                                       ▼ (systemd restart)
                              [HTTP :8880 /health ✓]
```

### Key Design Decisions

- **Base64-encoded URLs**: All HuggingFace and YouTube URLs are stored as base64 strings in playbook variables to prevent clipboard/terminal path stripping during copy-paste operations.
- **Idempotent downloads**: Model downloads use `creates:` guards to skip re-downloading if the `.onnx.json` file already exists.
- **GPU-first, CPU-fallback**: The ONNX inference session is configured with `providers=["CUDAExecutionProvider", "CPUExecutionProvider"]`, automatically selecting the best available backend.
- **Alpine vs. Ubuntu split**: Alpine nodes use native `apk` packages (`py3-onnxruntime`) with zero C++ compilation; Ubuntu nodes use a Python venv with `pip`-installed `onnxruntime-gpu` for CUDA acceleration.
- **Legacy retirement**: The migration playbook explicitly stops and disables old `raphael-tts` services on decommissioned nodes, preventing port conflicts and resource waste.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 07:41 AM EST.*
