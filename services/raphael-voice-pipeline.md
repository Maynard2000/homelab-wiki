# Raphael Voice Pipeline – End-to-End Voice Orchestration

## Overview

The Raphael Voice Pipeline is a multi-node, Ansible-driven system that trains, fine-tunes, exports, and deploys a custom neural TTS (text-to-speech) voice for the homelab assistant. It leverages the **Piper** TTS framework and **ONNX Runtime** to produce speech synthesis across heterogeneous hardware—Raspberry Pi 4, Lenovo ThinkPad P53, a z170n workstation with GTX 1080 Ti, and an NVIDIA AGX Orin. The pipeline is fully automated via Ansible playbooks stored in `homelab-iac`.

---

## 1. What Is Installed & Configured

| Component | Location | Purpose |
|-----------|----------|---------|
| Piper voice model (`en_US-amy-medium.onnx` + `.json`) | `/opt/piper/voices/` or `/opt/raphael-tts/models/` | Base ONNX neural voice model downloaded from HuggingFace (`rhasppy/piper-voices`) |
| Fine-tuned `raphael.onnx` + `raphael.onnx.json` | `/opt/raphael-multimodal/tts/voices/` (agx-orin) | Custom-trained voice exported from Lightning checkpoint |
| TTS HTTP server (`server.py`) | `/opt/piper/server.py` | Python HTTP API serving synthesized audio |
| Synthesis wrapper (`raphael_speak.py`) | `/opt/raphael-tts/scripts/` | CLI script for on-device text-to-speech |
| Reference audio extractor (`extract_ref.sh`) | `/opt/raphael-tts/scripts/` | Pulls and cleans a reference voice clip from YouTube |
| Training pipeline | `/opt/raphael-train/` (z170n) | Fine-tunes the voice model on a GPU |
| Systemd unit `raphael-tts` | Managed on agx-orin, pi4-worker-01, thinkpad-p53 | Keeps the TTS service running |

---

## 2. What Each Service/Component Does

### TTS HTTP Server (`server.py`)

A lightweight Python server using `ThreadingHTTPServer` that loads the ONNX model into memory at startup. It accepts text input, converts it to phoneme IDs via **espeak-ng**, runs inference through **onnxruntime** (with CUDA GPU acceleration when available, falling back to CPU), and returns raw PCM audio. A `/health` endpoint is exposed on **port 8880** for readiness checks.

### Voice Training Pipeline (z170n)

Deployed to `/opt/raphael-train/` with its own Python venv. It downloads a pre-trained checkpoint (epoch 1999, step 164000) from HuggingFace and fine-tunes the model on custom audio data using the Piper training framework with Lightning. The output is a `.ckpt` file ready for ONNX export.

### Model Export & Migration (`migrate-raphael-voice.yml`)

This playbook performs a three-host orchestration:

1. **thinkpad-p53** – Finds the latest fine-tuned `.ckpt`, exports it to `raphael.onnx` via `piper.train.export_onnx`, and fetches the artifacts to the Ansible control node (`ai-master`).
2. **agx-orin** – Receives the exported model, places it in the voices directory, restarts the `raphael-tts` systemd service, and verifies health via HTTP.
3. **pi4-worker-01** – Legacy node; the playbook stops and disables the old TTS service here.

### Reference Audio Extractor (`extract_ref.sh`)

Uses `yt-dlp` to download a specific section (09:52–10:11) from a YouTube video, then applies `ffmpeg` filtering (highpass 120 Hz, lowpass 8 kHz, loudness normalization) to produce a clean mono WAV reference clip at 22050 Hz. This reference is used during voice training to shape the target voice characteristics.

### Synthesis Wrapper (`raphael_speak.py`)

A standalone Python script deployed on Alpine-based nodes (like pi4-worker-01) that performs text-to-speech directly using `onnxruntime` and `espeak-ng` without requiring a full HTTP server—suitable for resource-constrained devices.

---

## 3. How It Is Deployed & Wired Together

### Deployment Targets & Playbooks

| Playbook | Target Host(s) | OS | Key Action |
|----------|---------------|-----|------------|
| `deploy_raphael_tts_alpine.yml` | `pi4-worker-01` | Alpine Linux | Installs native `py3-onnxruntime`, `py3-numpy`, `espeak-ng` via `apk`; deploys synthesis scripts |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Ubuntu | Creates Python venv with `onnxruntime-gpu`; deploys HTTP server with CUDA support |
| `deploy_raphael_train_z170n.yml` | `z170n` | Linux (GTX 1080 Ti) | Sets up training venv, downloads checkpoint, prepares fine-tuning |
| `migrate-raphael-voice.yml` | `thinkpad-p53` → `agx-orin` → `pi4-worker-01` | Multi | Exports model, deploys to production node, retires legacy |
| `deploy_tts.yml` | `pi4-worker-01` | Alpine | Quick-update of voice tuning and service restart |

### Data Flow

```
YouTube Reference Audio
        │
        ▼ (yt-dlp + ffmpeg)
  Clean WAV reference clip
        │
        ▼ (training on z170n)
  Fine-tuned .ckpt checkpoint
        │
        ▼ (export_onnx on thinkpad-p53)
  raphael.onnx + raphael.onnx.json
        │
        ▼ (Ansible fetch → copy to agx-orin)
  Production voice model
        │
        ▼ (systemd restart + health check)
  TTS API on port 8880
```

### Ports & Services

- **Port 8880** – Raphael TTS HTTP endpoint on agx-orin (verified via `/health`).
- **Systemd unit `raphael-tts`** – Manages the long-running server process on agx-orin and legacy nodes.

### Key Design Decisions

- **Base64-encoded URLs** in playbook variables prevent terminal/clipboard corruption of long HuggingFace paths.
- **Multi-OS support**: Alpine uses native `apk` packages (no C++ compilation); Ubuntu uses a Python venv with GPU-accelerated `onnxruntime-gpu`.
- **Idempotent model downloads**: The `creates:` argument on download tasks ensures models are only fetched once.
- **Graceful retirement**: Legacy services on pi4-worker-01 are stopped with `failed_when: false` and `ignore_unreachable: true` to avoid breaking the playbook if the node is offline.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 12:06 UTC.*
