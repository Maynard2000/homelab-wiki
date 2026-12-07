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

A Bash script that uses **yt-dlp** to download a specific section (`09:52–10:11`) from a YouTube video, then applies **ffmpeg** post-processing: highpass at 120 Hz, lowpass at 8 kHz, loudness normalization to −16 LUFS, mono at 22050 Hz. The output (`raphael_ref_predator.wav`) serves as the clean reference clip for voice training.

### Training Pipeline (z170n)

Deployed via `deploy_raphael_train_z170n.yml`, this sets up an isolated Python venv at `/opt/raphael-train/.venv/` and downloads a pretrained Lightning checkpoint (`epoch=1999-step=164000.ckpt`) from HuggingFace. The raw dataset is staged at `/tmp/raw_dataset.zip`. This node uses the GTX 1080 Ti for GPU-accelerated fine-tuning.

### Model Export & Migration (`migrate-raphael-voice.yml`)

A multi-play playbook that:
1. Finds the newest `.ckpt` file on thinkpad-p53 (excluding the base checkpoint)
2. Exports it to ONNX format via `piper.train.export_onnx`
3. Fetches the exported files to the Ansible control node (`/tmp/raphael-voice/`)
4. Copies them to agx-orin at `/opt/raphael-multimodal/tts/voices/`
5. Restarts the `raphael-tts` systemd service on agx-orin
6. Verifies health via `http://localhost:8880/health`
7. Retires legacy TTS services on thinkpad-p53 and pi4-worker-01

---

## 3. How It Is Deployed & Wired Together

### Playbook Inventory

| Playbook | Target Host(s) | Role |
|----------|---------------|------|
| `deploy_raphael_tts_alpine.yml` | pi4-worker-01 | Native Alpine deployment (apk packages, no venv) |
| `deploy_raphael_tts_ubuntu.yml` | thinkpad-p53 | Ubuntu deployment with GPU venv |
| `deploy_tts.yml` | pi4-worker-01 | Quick-update: rewrites `server.py` and restarts |
| `deploy_raphael_train_z170n.yml` | z170n | Training environment setup |
| `migrate-raphael-voice.yml` | thinkpad-p53 → agx-orin | Export, migrate, and retire legacy |

### Deployment Flow

```
┌─────────────┐       ┌──────────────┐       ┌─────────────┐
│   z170n     │       │ thinkpad-p53 │       │  agx-orin   │
│  (Training) │──────▶│  (Export)    │──────▶│ (Inference) │
│ GTX 1080 Ti │ ckpt  │  ONNX export │ onnx  │  Port 8880  │
└─────────────┘       └──────────────┘       └─────────────┘
                                                     │
                              ┌──────────────────────┼──────────┐
                              ▼                      ▼          ▼
                       pi4-worker-01          (legacy, retired)
                       (Alpine native)
```

### Ports & Networking

- **Port 8880** — TTS HTTP server on all nodes running `server.py`. The `/health` endpoint returns JSON status. Synthesis requests POST text and receive raw PCM audio responses.

### Systemd Integration

The `raphael-tts` systemd unit is managed across nodes. The migration playbook explicitly restarts it on agx-orin after deploying new voice files, and stops/disables it on legacy nodes (thinkpad-p53, pi4-worker-01) once the fine-tuned voice is live on agx-orin.

### Data Flow Summary

1. **Reference audio** is extracted from YouTube via `extract_ref.sh` on pi4-worker-01
2. **Training** occurs on z170n using the raw dataset and pretrained checkpoint
3. **Export** converts the Lightning `.ckpt` to `.onnx` on thinkpad-p53
4. **Migration** copies the ONNX model to agx-orin and restarts the service
5. **Inference** is served on port 8880 from agx-orin (primary) or fallback nodes

### Package Management Differences

| Node | OS | Package Manager | Python Approach |
|------|----|-----------------|-----------------|
| pi4-worker-01 | Alpine | `apk` | System packages (`py3-onnxruntime`, `py3-numpy`) |
| thinkpad-p53 | Ubuntu | `apt` + `pip` | Virtualenv at `/opt/piper/venv/` with `onnxruntime-gpu` |
| z170n | Ubuntu | `apt` + `pip` | Virtualenv at `/opt/raphael-train/.venv/` |
| agx-orin | Linux (JetPack) | Pre-installed | Uses system Python with existing ONNX runtime |

### Security & Idempotency Notes

- URLs are **base64-encoded** in playbook variables to prevent clipboard/terminal path stripping
- Model downloads use `creates:` guards to ensure idempotent re-runs
- The `deploy_tts.yml` playbook uses `doas` or `sudo` (whichever is available) for privilege escalation on Alpine
- Ownership is explicitly set to the `maynard` user across all deployments

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 09:59 AM EST.*
