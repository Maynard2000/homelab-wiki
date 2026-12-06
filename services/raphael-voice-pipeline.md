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

A lightweight Python server using `ThreadingHTTPServer` that loads the ONNX model into memory at startup. It accepts text input, converts it to phoneme IDs via **espeak-ng**, runs inference through **onnxruntime** (with CUDA GPU acceleration when available, falling back to CPU), and returns raw PCM audio. A `/health` endpoint is exposed on **port 8880** for readiness checks. The model path and config path are hardcoded to `/opt/piper/voices/en_US-amy-medium.onnx` and its corresponding `.json` config.

### Synthesis Wrapper (`raphael_speak.py`)

A command-line Python script deployed to Alpine-based Pi nodes. It performs the same espeak-ng → phoneme-ID → ONNX inference flow as the HTTP server but operates as a one-shot CLI tool, writing output audio directly to disk. This is useful for scripted or batch synthesis without a running server.

### Reference Audio Extractor (`extract_ref.sh`)

A Bash script that uses `yt-dlp` to download a specific time section (`09:52–10:11`) from a YouTube video, then applies `ffmpeg` post-processing: highpass at 120 Hz, lowpass at 8 kHz, and loudness normalization (`loudnorm=I=-16:TP=-1.0:LRA=11`). The result is a clean mono 22050 Hz WAV file (`raphael_ref_predator.wav`) used as the reference voice for fine-tuning.

### Training Pipeline (z170n)

Deployed via `deploy_raphael_train_z170n.yml`, this playbook sets up an isolated Python venv at `/opt/raphael-train/.venv/` and downloads a pre-trained Lightning checkpoint (`epoch=1999-step=164000.ckpt`) from HuggingFace (`rhasppy/piper-checkpoints`). The raw dataset is staged from `/tmp/raw_dataset.zip`. Fine-tuning runs on the GTX 1080 Ti GPU.

### Voice Migration & Export (`migrate-raphael-voice.yml`)

This playbook handles the full lifecycle of a fine-tuned voice:

1. **Export** – Finds the newest `.ckpt` file on thinkpad-p53, runs `piper.train.export_onnx` to convert it to `raphael.onnx`, and pairs it with the training config as `raphael.onnx.json`.
2. **Deploy** – Copies both files to agx-orin at `/opt/raphael-multimodal/tts/voices/`, restarts the `raphael-tts` systemd service, and polls `http://localhost:8880/health` (up to 5 retries, 1-second delay) until a 200 response confirms the voice is live.
3. **Retire** – Stops and disables the legacy `raphael-tts` service on pi4-worker-01 and thinkpad-p53 to avoid stale endpoints.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbook Map

| Playbook | Target Host(s) | Role |
|----------|---------------|------|
| `deploy_raphael_tts_alpine.yml` | pi4-worker-01 | Installs native Alpine packages (`py3-onnxruntime`, `espeak-ng`, `ffmpeg`, `yt-dlp`), creates directory structure, downloads base voice model, deploys `raphael_speak.py` and `extract_ref.sh` |
| `deploy_raphael_tts_ubuntu.yml` | thinkpad-p53 | Installs apt dependencies, creates a Python venv with `onnxruntime-gpu` + `numpy`, downloads voice model, deploys `server.py` HTTP server |
| `deploy_raphael_train_z170n.yml` | z170n | Sets up training venv, downloads Lightning checkpoint and raw dataset for GPU fine-tuning |
| `migrate-raphael-voice.yml` | thinkpad-p53 → agx-orin | Exports fine-tuned checkpoint to ONNX, deploys to AGX Orin, verifies health, retires legacy services |
| `deploy_tts.yml` | pi4-worker-01 | Quick-update playbook that rewrites `server.py` in-place and restarts the service (used for tuning iterations) |

### Data Flow

```
┌─────────────┐   yt-dlp + ffmpeg    ┌──────────────┐
│  YouTube    │ ──────────────────▶  │ pi4-worker-01 │
│  (ref clip) │                      │ /opt/raphael- │
└─────────────┘                      │ tts/refs/     │
                                     └──────┬───────┘
                                            │ reference WAV
                                            ▼
┌─────────────┐   Lightning ckpt     ┌──────────────┐
│ HuggingFace │ ──────────────────▶  │    z170n     │
│ (pretrained │                      │  (GTX 1080)  │
│  checkpoint)│                      │  Fine-tuning │
└─────────────┘                      └──────┬───────┘
                                            │ .ckpt
                                            ▼
                                     ┌──────────────┐
                                     │ thinkpad-p53 │
                                     │ Export to    │
                                     │ raphael.onnx │
                                     └──────┬───────┘
                                            │ fetch to control node
                                            ▼
                                     ┌──────────────┐
                                     │  agx-orin    │
                                     │ /opt/raphael-│
                                     │ multimodal/  │
                                     │ tts/voices/  │
                                     │ :8880/health │
                                     └──────────────┘
```

### Ports & Service Management

- **Port 8880** – The TTS HTTP server listens here on all nodes running `server.py`. The `/health` endpoint returns JSON confirming the loaded model.
- **Systemd unit `raphael-tts`** – Present on agx-orin, pi4-worker-01, and thinkpad-p53. Ansible manages it via `ansible.builtin.systemd` with `state: restarted` or `state: stopped`.
- **Privilege escalation** – Alpine nodes use `doas` (with `sudo` fallback); Ubuntu nodes use `become: true` (sudo).

### Key Design Decisions

- **Base64-encoded URLs** in playbook variables prevent clipboard/terminal path stripping during copy-paste of long HuggingFace URLs.
- **Platform-specific playbooks** (Alpine vs. Ubuntu) avoid forcing C++ compilation on resource-constrained Pi hardware by using native `apk` packages (`py3-onnxruntime`) instead of pip-installed wheels.
- **Idempotent model downloads** – The `creates:` argument on download tasks ensures models are only fetched if the `.onnx.json` config file doesn't already exist.
- **GPU-first, CPU-fallback** – The ONNX session is initialized with `providers=["CUDAExecutionProvider", "CPUExecutionProvider"]`, so the same code runs on both the ThinkPad (GPU) and the Pi (CPU-only) without modification.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 21:35 UTC.*
