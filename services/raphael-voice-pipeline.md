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

A CLI script deployed to `/opt/raphael-tts/scripts/` on Alpine-based nodes (pi4-worker-01). It provides a simple command-line interface for on-device text-to-speech without requiring the full HTTP server stack.

### Reference Audio Extractor (`extract_ref.sh`)

A Bash script that uses `yt-dlp` to download a specific section (09:52–10:11) from a YouTube video, then applies `ffmpeg` post-processing—highpass at 120 Hz, lowpass at 8 kHz, loudness normalization to −16 LUFS with true-peak limiting at −1.0 dBTP. The output is a mono 22050 Hz WAV file saved to `/opt/raphael-tts/refs/raphael_ref_predator.wav`. This clean reference clip feeds the training pipeline.

### Training Pipeline (z170n)

Deployed via `deploy_raphael_train_z170n.yml`, this sets up an isolated Python venv at `/opt/raphael-train/.venv/` and downloads a pre-trained Lightning checkpoint (epoch 1999, step 164000) from HuggingFace (`rhasppy/piper-checkpoints`). The GTX 1080 Ti provides CUDA acceleration for fine-tuning the voice model on the reference dataset.

### Voice Migration & Export (`migrate-raphael-voice.yml`)

A multi-host playbook that:
1. Finds the newest `.ckpt` file on thinkpad-p53 (excluding the base model checkpoint).
2. Exports it to ONNX format via `piper.train.export_onnx`.
3. Fetches the exported files to the Ansible control node (`/tmp/raphael-voice/`).
4. Deploys `raphael.onnx` and `raphael.onnx.json` to agx-orin at `/opt/raphael-multimodal/tts/voices/`.
5. Restarts the `raphael-tts` systemd service on agx-orin and verifies health via `http://localhost:8880/health`.
6. Retires legacy TTS services on thinkpad-p53 and pi4-worker-01.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target Host(s) | Role |
|----------|---------------|------|
| `deploy_raphael_tts_alpine.yml` | pi4-worker-01 | Installs native Alpine packages (`py3-onnxruntime`, `espeak-ng`, `ffmpeg`, `yt-dlp`), downloads voice model, deploys synthesis wrapper and reference extractor |
| `deploy_raphael_tts_ubuntu.yml` | thinkpad-p53 | Installs apt dependencies, creates Python venv with `onnxruntime-gpu`, downloads voice model, deploys `server.py` HTTP server |
| `deploy_raphael_train_z170n.yml` | z170n | Sets up training venv, downloads Lightning checkpoint for fine-tuning |
| `migrate-raphael-voice.yml` | thinkpad-p53 → agx-orin | Exports fine-tuned checkpoint to ONNX, deploys to AGX Orin, retires legacy services |
| `deploy_tts.yml` | pi4-worker-01 | Quick-update playbook that rewrites `server.py` and restarts the service |

### Data Flow

```
YouTube Reference Audio
        │
        ▼ (extract_ref.sh on pi4-worker-01)
raphael_ref_predator.wav
        │
        ▼ (training on z170n with GTX 1080 Ti)
Fine-tuned .ckpt (Lightning checkpoint)
        │
        ▼ (export on thinkpad-p53 via piper.train.export_onnx)
raphael.onnx + raphael.onnx.json
        │
        ▼ (migrate-raphael-voice.yml deploys to agx-orin)
/opt/raphael-multimodal/tts/voices/
        │
        ▼ (raphael-tts systemd service on port 8880)
HTTP API → PCM audio output
```

### Ports & Service Management

- **Port 8880**: All TTS HTTP servers (both base and fine-tuned) listen here. The `/health` endpoint returns JSON status for readiness verification.
- **Systemd unit `raphael-tts`**: Manages the lifecycle of the TTS server on each node. Ansible tasks use `ansible.builtin.systemd` to restart or stop/disable the service during deployments and migrations.
- **Health verification**: After deployment, the migration playbook polls `http://localhost:8880/health` with up to 5 retries (1-second delay) until a 200 response is received.

### Package Management by OS

| Node | OS | Package Manager | Key Packages |
|------|----|----------------|--------------|
| pi4-worker-01 | Alpine | `apk` | `py3-onnxruntime`, `py3-numpy`, `espeak-ng`, `ffmpeg`, `yt-dlp` |
| thinkpad-p53 | Ubuntu | `apt` + `pip` (venv) | `python3`, `espeak-ng`, `ffmpeg`, `onnxruntime-gpu`, `numpy` |
| z170n | Ubuntu | `apt` + `pip` (venv) | `python3`, training dependencies |
| agx-orin | (JetPack) | Pre-configured | Runs the fine-tuned model via systemd |

### URL Encoding Strategy

All external download URLs (HuggingFace models, YouTube references) are stored as **base64-encoded strings** in playbook variables. This prevents clipboard/terminal path stripping issues during copy-paste operations. Each playbook task decodes the URL at runtime via `base64 -d` before passing it to `curl` or `yt-dlp`.

### Idempotency & Safety

- Model downloads use `creates:` guards to skip if the `.onnx.json` file already exists.
- Legacy directories (e.g., `/opt/raphael-tts/bin` from old glibc Piper tarballs) are explicitly removed.
- The migration playbook uses `failed_when: false` on legacy service retirement to avoid blocking if a service doesn't exist.
- The `ignore_unreachable: true` flag on the pi4-worker-01 retirement task ensures the playbook continues even if that node is offline.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 15:34 UTC.*
