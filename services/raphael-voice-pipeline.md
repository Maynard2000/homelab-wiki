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

A command-line Python script deployed to Alpine-based nodes (pi4-worker-01). It provides a simple interface: pass text, get audio output. It uses the same espeak-ng → phoneme ID → ONNX inference chain as the HTTP server but runs as a one-shot CLI invocation rather than a persistent service.

### Reference Audio Extractor (`extract_ref.sh`)

A Bash script that uses `yt-dlp` to download a specific section (09:52–10:11) from a YouTube video, then applies `ffmpeg` filtering—highpass at 120 Hz, lowpass at 8 kHz, loudness normalization to −16 LUFS—producing a clean mono 22050 Hz WAV file (`raphael_ref_predator.wav`). This reference clip serves as the target voice timbre for fine-tuning.

### Training Pipeline (z170n)

Deployed via `deploy_raphael_train_z170n.yml`, this sets up an isolated Python venv at `/opt/raphael-train/.venv/` and downloads a pretrained Lightning checkpoint (`epoch=1999-step=164000.ckpt`) from HuggingFace. The pipeline fine-tunes the voice model on the GTX 1080 Ti using the extracted reference audio dataset.

### Voice Export & Migration (`migrate-raphael-voice.yml`)

A multi-host playbook that:
1. Finds the newest `.ckpt` file on thinkpad-p53
2. Exports it to ONNX format via `piper.train.export_onnx`
3. Fetches the exported files to the Ansible control node (`/tmp/raphael-voice/`)
4. Copies them to agx-orin at `/opt/raphael-multimodal/tts/voices/`
5. Restarts the `raphael-tts` systemd service on agx-orin
6. Verifies health via HTTP GET to `localhost:8880/health`
7. Retires legacy TTS services on thinkpad-p53 and pi4-worker-01

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbook Map

| Playbook | Target Host(s) | Role |
|----------|---------------|------|
| `deploy_raphael_tts_alpine.yml` | pi4-worker-01 | Installs native Alpine packages (`py3-onnxruntime`, `espeak-ng`, `ffmpeg`, `yt-dlp`), downloads voice model, deploys CLI scripts |
| `deploy_raphael_tts_ubuntu.yml` | thinkpad-p53 | Installs apt packages, creates Python venv with `onnxruntime-gpu`, downloads model, deploys `server.py` |
| `deploy_raphael_train_z170n.yml` | z170n | Sets up training venv, downloads Lightning checkpoint |
| `migrate-raphael-voice.yml` | thinkpad-p53 → agx-orin | Exports fine-tuned checkpoint to ONNX, deploys to AGX Orin, retires legacy nodes |
| `deploy_tts.yml` | pi4-worker-01 | Quick-update playbook that rewrites `server.py` in-place and restarts the service |

### Data Flow

```
[YouTube Reference Audio]
        │
        ▼ (yt-dlp + ffmpeg)
[raphael_ref_predator.wav] ──► [z170n Training Pipeline]
                                        │
                                        ▼ (fine-tuning on GTX 1080 Ti)
                              [Lightning .ckpt checkpoint]
                                        │
                                        ▼ (export_onnx on thinkpad-p53)
                              [raphael.onnx + .json]
                                        │
                                        ▼ (Ansible copy to agx-orin)
                    [/opt/raphael-multimodal/tts/voices/]
                                        │
                                        ▼ (systemd restart)
                          [raphael-tts service :8880]
```

### Ports & Service Management

- **Port 8880**: The TTS HTTP server listens here on all nodes running `server.py`. Health checks hit `http://localhost:8880/health`.
- **Systemd unit `raphael-tts`**: Manages the lifecycle of the TTS server. Ansible uses `ansible.builtin.systemd` to restart or stop/disable it during migrations.
- **Privilege escalation**: Alpine nodes use `doas` (with `sudo` fallback); Ubuntu nodes use `become: true` (standard sudo).

### Dependency Strategy

The pipeline uses **base64-encoded URLs** in playbook variables to prevent clipboard/terminal path stripping during copy-paste operations. At runtime, each URL is decoded with `base64 -d` before being passed to `curl`. This is a deliberate operational security measure for air-gapped or restricted environments.

On Alpine (pi4-worker-01), native packages (`py3-onnxruntime`) are used to avoid C++ compilation entirely. On Ubuntu (thinkpad-p53), a Python venv with `onnxruntime-gpu` provides CUDA-accelerated inference. The AGX Orin runs its own native ONNX Runtime installation managed outside these playbooks.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 23:33 UTC.*
