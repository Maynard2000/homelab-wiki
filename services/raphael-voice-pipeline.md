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

A command-line Python script deployed to Alpine-based nodes (pi4-worker-01). It provides a simple interface: pass text, get audio output. It uses the same espeak-ng → phoneme ID → ONNX inference pipeline as the HTTP server but runs as a one-shot CLI invocation rather than a persistent service.

### Reference Audio Extractor (`extract_ref.sh`)

A Bash script that downloads a specific time segment (`09:52–10:11`) from a YouTube video using `yt-dlp`, then post-processes it with `ffmpeg`—applying highpass/lowpass filtering and loudness normalization (`loudnorm=I=-16:TP=-1.0:LRA=11`)—to produce a clean 22050 Hz mono WAV reference clip at `/opt/raphael-tts/refs/raphael_ref_predator.wav`. This reference is used during voice fine-tuning.

### Training Pipeline (z170n)

Deployed via `deploy_raphael_train_z170n.yml`, this sets up an isolated Python venv at `/opt/raphael-train/.venv/` and downloads a pre-trained Lightning checkpoint (`epoch=1999-step=164000.ckpt`) from HuggingFace. The z170n workstation's GTX 1080 Ti provides the GPU compute for fine-tuning the voice model on the reference dataset.

### Voice Migration & Export (`migrate-raphael-voice.yml`)

A multi-host playbook that orchestrates the full lifecycle: it finds the newest Lightning checkpoint on thinkpad-p53, exports it to ONNX format via `piper.train.export_onnx`, fetches the artifacts to the Ansible control node (`/tmp/raphael-voice/`), then pushes `raphael.onnx` and `raphael.onnx.json` to agx-orin at `/opt/raphael-multimodal/tts/voices/`. After deployment, it restarts the `raphael-tts` systemd service on agx-orin and verifies health via `http://localhost:8880/health` (retries 5×, 1s delay). It also retires legacy TTS services on thinkpad-p53 and pi4-worker-01.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbook Map

| Playbook | Target Host(s) | Role |
|----------|---------------|------|
| `deploy_raphael_tts_alpine.yml` | pi4-worker-01 | Installs native Alpine packages (`py3-onnxruntime`, `espeak-ng`, `ffmpeg`, `yt-dlp`), downloads voice model, deploys `raphael_speak.py` and `extract_ref.sh` |
| `deploy_raphael_tts_ubuntu.yml` | thinkpad-p53 | Installs apt dependencies, creates Python venv with `onnxruntime-gpu`, downloads voice model, deploys `server.py` |
| `deploy_raphael_train_z170n.yml` | z170n | Sets up training venv, downloads Lightning checkpoint for fine-tuning |
| `migrate-raphael-voice.yml` | thinkpad-p53 → agx-orin | Exports fine-tuned checkpoint to ONNX, deploys to AGX Orin, restarts service, verifies health |
| `deploy_tts.yml` | pi4-worker-01 | Quick-update playbook: rewrites `server.py` in-place and restarts the service |

### Data Flow

```
┌─────────────┐    checkpoint     ┌──────────────┐   ONNX export    ┌─────────────┐
│   z170n     │ ───────────────► │ thinkpad-p53 │ ──────────────►  │  agx-orin   │
│ (training)  │   .ckpt file     │  (export)    │  raphael.onnx    │ (inference) │
└─────────────┘                  └──────────────┘                   └─────────────┘
                                       │                                    │
                                       │ base model download               │ port 8880
                                       ▼                                    ▼
                                 HuggingFace                       /health endpoint
                                 (rhasppy/piper-voices)           systemd: raphael-tts
```

### Ports & Service Management

- **Port 8880** — TTS HTTP API on all nodes running `server.py` or the `raphael-tts` systemd unit.
- **Systemd unit `raphael-tts`** — Manages the persistent TTS process on agx-orin (and previously on pi4-worker-01/thinkpad-p53). Restarted via `ansible.builtin.systemd` after model updates.
- **Health verification** — Post-deployment, Ansible hits `http://localhost:8880/health` with retries to confirm the service loaded the new model successfully.

### Dependency Strategy by OS

- **Alpine (pi4-worker-01):** Uses `apk` packages (`py3-onnxruntime`, `py3-numpy`) — zero C++ compilation required. No Python venv; system-wide packages.
- **Ubuntu (thinkpad-p53):** Uses `apt` for system deps, then a dedicated Python venv at `/opt/piper/venv/` with `onnxruntime-gpu` for CUDA-accelerated inference.
- **All URLs are base64-encoded** in playbook variables to prevent clipboard/terminal path stripping during copy-paste operations.

### Directory Layout (per node)

```
/opt/raphael-tts/
├── models/          # .onnx and .onnx.json voice files
├── refs/            # Reference audio clips (raphael_ref_predator.wav)
├── output/          # Synthesized audio output
└── scripts/         # raphael_speak.py, extract_ref.sh

/opt/piper/
├── voices/          # en_US-amy-medium.onnx + .json
├── venv/            # Python venv (Ubuntu nodes)
└── server.py        # HTTP TTS server
```

The pipeline is idempotent: model downloads use `creates:` guards, directory creation is loop-based, and service restarts are declarative via systemd module.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 17:33 UTC.*
