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

A command-line Python script deployed to Alpine-based workers (pi4-worker-01). It provides a simple interface: pass text as an argument, and it runs the same espeak-ng → phoneme ID → ONNX inference pipeline locally, writing audio output to disk. This is used for on-device speech without needing the HTTP server.

### Reference Audio Extractor (`extract_ref.sh`)

A Bash script that uses `yt-dlp` to download a specific section (09:52–10:11) from a YouTube video, then applies ffmpeg post-processing—highpass at 120 Hz, lowpass at 8 kHz, loudness normalization to −16 LUFS with true-peak limiting—to produce a clean mono 22050 Hz WAV reference clip (`raphael_ref_predator.wav`). This reference audio feeds the training pipeline.

### Training Pipeline (z170n)

Deployed via `deploy_raphael_train_z170n.yml`, this sets up an isolated Python venv at `/opt/raphael-train/.venv/` and downloads a pre-trained Lightning checkpoint (epoch 1999, step 164000) from HuggingFace (`rhasppy/piper-checkpoints`). The raw dataset is staged at `/tmp/raw_dataset.zip`. Fine-tuning runs on the GTX 1080 Ti GPU.

### Voice Migration & Export (`migrate-raphael-voice.yml`)

A three-play orchestration that: (1) finds the newest `.ckpt` file on thinkpad-p53, exports it to ONNX format via `piper.train.export_onnx`, (2) fetches the exported model to the Ansible control node's `/tmp/raphael-voice/`, then (3) copies it to agx-orin at `/opt/raphael-multimodal/tts/voices/`, restarts the `raphael-tts` systemd service, and verifies health via `http://localhost:8880/health`. It also retires the legacy TTS service on pi4-worker-01.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbook Map

| Playbook | Target Host(s) | Role |
|----------|---------------|------|
| `deploy_raphael_tts_alpine.yml` | pi4-worker-01 | Installs native Alpine packages (`py3-onnxruntime`, `espeak-ng`, `ffmpeg`, `yt-dlp`), creates directory structure under `/opt/raphael-tts/`, downloads the base voice model, deploys `extract_ref.sh` and `raphael_speak.py` |
| `deploy_raphael_tts_ubuntu.yml` | thinkpad-p53 | Installs apt dependencies, creates `/opt/piper/` and `/opt/raphael-tts/`, builds a Python venv with `onnxruntime-gpu` + `numpy`, downloads the voice model, deploys `server.py` |
| `deploy_raphael_train_z170n.yml` | z170n | Sets up training venv, downloads Lightning checkpoint and raw dataset for GPU fine-tuning |
| `migrate-raphael-voice.yml` | thinkpad-p53 → agx-orin | Exports fine-tuned checkpoint to ONNX, deploys to AGX Orin, restarts service, verifies health |
| `deploy_tts.yml` | pi4-worker-01 | Quick-update playbook that rewrites `server.py` in-place and restarts the service (used for tuning iterations) |

### Data Flow

```
┌─────────────┐    raw dataset + ckpt     ┌─────────────┐
│   z170n     │ ──────────────────────── ► │  Fine-tune   │
│ (GTX 1080)  │                           │  Lightning    │
└─────────────┘                           └──────┬──────┘
                                                 │ .ckpt
                                                 ▼
┌─────────────┐   export_onnx            ┌─────────────┐
│ thinkpad-p53│ ◄────────────────────── │  Checkpoint   │
│             │ ─── raphael.onnx ──┐    └─────────────┘
└─────────────┘                    │
                                   │ ansible fetch → /tmp/raphael-voice/
                                   ▼
                            ┌─────────────┐
                            │  agx-orin   │  /opt/raphael-multimodal/tts/voices/
                            │  (systemd)  │  port 8880 → /health
                            └─────────────┘
```

### Ports & Service Management

- **Port 8880** — TTS HTTP API on all nodes running `server.py` or the `raphael-tts` systemd unit.
- **Systemd unit `raphael-tts`** — deployed on agx-orin, pi4-worker-01, and thinkpad-p53. Managed via `ansible.builtin.systemd` with `state: restarted` or `state: stopped` as needed.
- **Health verification** — the migration playbook polls `http://localhost:8880/health` with up to 5 retries (1-second delay) until HTTP 200 is returned.

### Key Design Decisions

- **Base64-encoded URLs** in playbook variables prevent clipboard/terminal stripping of long HuggingFace paths.
- **Platform-specific playbooks** (Alpine vs. Ubuntu) handle package differences: Alpine uses `apk` with pre-built `py3-onnxruntime`; Ubuntu uses `apt` + a Python venv with `onnxruntime-gpu` for CUDA acceleration.
- **Idempotent model downloads** — the `creates:` argument on download tasks ensures models are only fetched if missing.
- **Legacy retirement** — the migration playbook explicitly stops and disables old `raphael-tts` units on pi4-worker-01 and thinkpad-p53 after the new voice is live on agx-orin.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 02:45 PM EST.*
