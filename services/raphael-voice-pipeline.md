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

A lightweight Python server using `ThreadingHTTPServer` that loads the ONNX model into memory at startup. It accepts text input, converts it to phoneme IDs via **espeak-ng**, runs inference through **onnxruntime** (with CUDA GPU acceleration when available, falling back to CPU), and returns raw PCM audio. A `/health` endpoint is exposed on **port 8880** for readiness checks. The model path and config path are hardcoded to `/opt/piper/voices/en_US-amy-medium.onnx` and its companion `.json`.

### Synthesis Wrapper (`raphael_speak.py`)

A CLI script deployed to Alpine-based workers (pi4-worker-01) that invokes the ONNX model directly from the command line. It uses the same espeak-ng → phoneme ID → ONNX inference chain as the HTTP server but outputs audio to a file or speaker without requiring a running HTTP service.

### Reference Audio Extractor (`extract_ref.sh`)

A Bash script that downloads a specific time segment (`09:52–10:11`) from a YouTube video using `yt-dlp`, then post-processes it with `ffmpeg`—applying highpass/lowpass filtering and loudness normalization (`loudnorm=I=-16:TP=-1.0:LRA=11`)—to produce a clean mono 22050 Hz reference clip at `/opt/raphael-tts/refs/raphael_ref_predator.wav`. This clip serves as the voice reference for fine-tuning.

### Training Pipeline (`deploy_raphael_train_z170n.yml`)

Deploys a full training environment on the z170n workstation. It creates a Python venv at `/opt/raphael-train/.venv/`, downloads a pre-trained Lightning checkpoint (`epoch=1999-step=164000.ckpt`) from HuggingFace (`rhasppy/piper-checkpoints`), and unzips a raw dataset from `/tmp/raw_dataset.zip`. This is where the base Amy voice is fine-tuned into the custom Raphael voice.

### Voice Migration Playbook (`migrate-raphael-voice.yml`)

A three-stage playbook that: (1) finds the latest fine-tuned `.ckpt` on thinkpad-p53, exports it to ONNX via `piper.train.export_onnx`, and fetches the result to the Ansible control node; (2) copies `raphael.onnx` and `raphael.onnx.json` to agx-orin at `/opt/raphael-multimodal/tts/voices/`, restarts the `raphael-tts` systemd service, and verifies health via `http://localhost:8880/health`; (3) stops and disables the legacy TTS service on pi4-worker-01.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbook Inventory

| Playbook | Target Host(s) | Role |
|----------|---------------|------|
| `deploy_raphael_tts_alpine.yml` | pi4-worker-01 | Installs native Alpine packages (`py3-onnxruntime`, `py3-numpy`, `espeak-ng`, `ffmpeg`, `yt-dlp`), downloads the base Amy model, deploys `raphael_speak.py` and `extract_ref.sh` |
| `deploy_raphael_tts_ubuntu.yml` | thinkpad-p53 | Installs apt dependencies, creates a Python venv with `onnxruntime-gpu`, downloads the model, deploys `server.py` |
| `deploy_raphael_train_z170n.yml` | z170n | Sets up training venv, downloads checkpoint and dataset |
| `migrate-raphael-voice.yml` | thinkpad-p53 → agx-orin → pi4-worker-01 | Exports fine-tuned model, deploys to AGX Orin, retires legacy services |
| `deploy_tts.yml` | pi4-worker-01 | Quick-update: rewrites `server.py` in-place and restarts the service |

### Data Flow

```
┌─────────────┐    .ckpt     ┌──────────────┐   .onnx    ┌──────────────┐
│   z170n     │─────────────▶│ thinkpad-p53 │───────────▶│   agx-orin   │
│  (training) │  Lightning   │  (export to  │  ONNX via  │ (inference   │
│  GTX 1080Ti │  checkpoint  │   ONNX)      │  fetch/    │  production) │
└─────────────┘              └──────────────┘  copy)     └──────────────┘
                                                          port 8880
```

1. **Training** on z170n produces a Lightning `.ckpt` file.
2. **Export** on thinkpad-p53 converts the checkpoint to `raphael.onnx` using `piper.train.export_onnx`.
3. **Migration** copies the ONNX model to agx-orin, restarts `raphael-tts`, and health-checks on port 8880.
4. **Inference** on agx-orin (and optionally pi4-worker-01/thinkpad-p53) serves synthesized audio via the HTTP API.

### Key Ports & Endpoints

| Port | Service | Host |
|------|---------|------|
| 8880 | TTS HTTP API (`/health`, synthesis) | agx-orin, thinkpad-p53, pi4-worker-01 |

### Systemd Integration

The `raphael-tts` systemd unit is managed across all inference nodes. The migration playbook explicitly restarts it on agx-orin after deploying new model files, and stops/disables it on legacy nodes (pi4-worker-01, thinkpad-p53) once the AGX Orin takes over as the production inference host.

### OS-Specific Deployment Strategy

- **Alpine** (pi4-worker-01): Uses `apk` for native packages (`py3-onnxruntime`, `py3-numpy`)—zero C++ compilation required. Model stored under `/opt/raphael-tts/models/`.
- **Ubuntu** (thinkpad-p53): Uses `apt` + Python venv with `onnxruntime-gpu` for CUDA-accelerated inference. Model stored under `/opt/piper/voices/`.
- **AGX Orin**: Receives the fine-tuned model via Ansible `copy` module; runs the same `raphael-tts` systemd service on port 8880.

All download URLs are base64-encoded in playbook variables to prevent clipboard/terminal path stripping during manual intervention.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 01:19 AM EST.*
