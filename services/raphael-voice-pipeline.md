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

A command-line script deployed to Alpine-based Pi nodes. It provides direct on-device text-to-speech without requiring the HTTP server, using the same ONNX Runtime + espeak-ng phoneme pipeline.

### Reference Audio Extractor (`extract_ref.sh`)

A Bash script that uses `yt-dlp` to download a specific section (09:52–10:11) from a YouTube video, then applies `ffmpeg` filtering (highpass at 120 Hz, lowpass at 8 kHz, loudness normalization to −16 LUFS) to produce a clean mono 22050 Hz WAV reference clip at `/opt/raphael-tts/refs/raphael_ref_predator.wav`.

### Training Pipeline (z170n)

Deployed via `deploy_raphael_train_z170n.yml`, this sets up an isolated Python venv at `/opt/raphael-train/.venv/` and downloads a pre-trained Lightning checkpoint (epoch 1999, step 164000) from HuggingFace (`rhasppy/piper-checkpoints`). The raw dataset is staged from `/tmp/raw_dataset.zip`. Fine-tuning runs on the GTX 1080 Ti.

### Voice Migration Playbook (`migrate-raphael-voice.yml`)

A multi-host playbook that exports the latest fine-tuned Lightning checkpoint to ONNX format on thinkpad-p53, fetches the artifacts to the control node, then pushes them to agx-orin. It also retires legacy TTS services on thinkpad-p53 and pi4-worker-01.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbook Map

| Playbook | Target Host(s) | Role |
|----------|---------------|------|
| `deploy_raphael_tts_alpine.yml` | pi4-worker-01 | Installs native Alpine packages (`py3-onnxruntime`, `espeak-ng`, `ffmpeg`, `yt-dlp`), downloads voice model, deploys scripts |
| `deploy_raphael_tts_ubuntu.yml` | thinkpad-p53 | Installs apt dependencies, creates Python venv with `onnxruntime-gpu`, downloads model, deploys `server.py` |
| `deploy_raphael_train_z170n.yml` | z170n | Sets up training venv, downloads checkpoint and dataset for fine-tuning |
| `migrate-raphael-voice.yml` | thinkpad-p53 → agx-orin | Exports checkpoint to ONNX, deploys to AGX Orin, retires legacy services |
| `deploy_tts.yml` | pi4-worker-01 | Quick-update: rewrites `server.py` in-place and restarts the service |

### Data Flow & Port Layout

```
┌─────────────┐         ┌──────────────────┐         ┌─────────────┐
│  z170n      │         │  thinkpad-p53    │         │  agx-orin   │
│  Training   │──ckpt──▶│  Export to ONNX  │──onnx──▶│  Inference  │
│  :8880? no  │         │  :8880 (legacy)  │         │  :8880      │
└─────────────┘         └──────────────────┘         └─────────────┘
                                                       ▲
┌─────────────┐                                       │
│  pi4-worker │──(standalone CLI or HTTP :8880)──────┘
└─────────────┘
```

- **Port 8880** is the canonical TTS HTTP endpoint on all nodes running `server.py` or the `raphael-tts` systemd unit.
- Health checks hit `http://localhost:8880/health` and expect HTTP 200.
- The migration playbook uses `ansible.builtin.fetch` to pull artifacts from thinkpad-p53 to the control node (`/tmp/raphael-voice/`), then `ansible.builtin.copy` to push them to agx-orin at `/opt/raphael-multimodal/tts/voices/`.

### Systemd & Service Management

The `raphael-tts` systemd unit is referenced across multiple playbooks:

- **agx-orin**: Restarted after voice deployment; health-verified with retries (5 attempts, 1-second delay).
- **thinkpad-p53**: Stopped and disabled during migration (legacy retirement).
- **pi4-worker-01**: Stopped and disabled during migration; `ignore_unreachable: true` allows graceful handling if the node is offline.

### Dependency Strategy by Platform

| Platform | Package Manager | ONNX Runtime | Notes |
|----------|----------------|--------------|-------|
| Alpine (pi4-worker-01) | `apk` | `py3-onnxruntime` (native, no C++ compilation) | Zero-compile; uses system Python |
| Ubuntu (thinkpad-p53) | `apt` + `pip` venv | `onnxruntime-gpu` in `/opt/piper/venv/` | CUDA-accelerated inference |
| z170n (training) | `pip` venv | Training-specific deps in `/opt/raphael-train/.venv/` | GTX 1080 Ti for fine-tuning |

### URL Encoding Convention

All external download URLs (HuggingFace models, YouTube reference audio) are stored as **base64-encoded strings** in playbook variables (e.g., `onnx_url_b64`, `json_url_b64`, `yt_url_b64`). This prevents clipboard/terminal path stripping and ensures reliable decoding at runtime via `base64 -d`.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 08:58 PM EST.*
