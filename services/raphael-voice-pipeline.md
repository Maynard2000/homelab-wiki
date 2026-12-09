# Raphael Voice Pipeline – End-to-End Voice Orchestration

## Overview

The Raphael Voice Pipeline is a multi-node, Ansible-driven system that trains, fine-tunes, exports, and deploys a custom neural TTS (text-to-speech) voice for the homelab assistant. It leverages the **Piper** TTS framework, **ONNX Runtime**, and **Kokoro** to produce speech synthesis across heterogeneous hardware. The pipeline is fully automated via Ansible playbooks stored in `homelab-iac`.

---

## 1. What Is Installed & Configured

| Component | Host(s) | Purpose |
|-----------|---------|---------|
| Piper voice model (`en_US-amy-medium.onnx` + `.json`) | `pi4-worker-01`, `thinkpad-p53` | Base ONNX neural voice from HuggingFace |
| Fine-tuned `raphael.onnx` + `.json` | `agx-orin` | Custom-trained voice exported from Lightning checkpoint |
| TTS HTTP server (`server.py`) | `thinkpad-p53`, `agx-orin` | Python HTTP API on port **8880** |
| Kokoro TTS engine | `agx-orin` | Kokoro-based synthesis with DSP post-processing |
| Synthesis wrapper (`raphael_speak.py`) | `pi4-worker-01` | CLI on-device text-to-speech |
| Reference audio extractor (`extract_ref.sh`) | `pi4-worker-01` | Pulls/cleans a reference voice clip from YouTube |
| Training pipeline | `thinkpad-p53` | Fine-tunes voice model via PyTorch Lightning |
| Systemd unit `raphael-tts` | `agx-orin`, `pi4-worker-01`, `thinkpad-p53` | Keeps TTS service running |
| Systemd unit `raphael-stt` | `agx-orin` | Faster-whisper STT sidecar |

---

## 2. What Each Service Does (Plain English)

- **Piper voice model** – A pre-trained neural TTS model (`en_US-amy-medium`) downloaded from `rhasppy/piper-voices` on HuggingFace. Serves as the base voice before fine-tuning.
- **Fine-tuned `raphael.onnx`** – The latest Lightning checkpoint is exported to ONNX format on `thinkpad-p53`, then deployed to `agx-orin` as the production voice.
- **TTS HTTP server** – A lightweight Python server exposing `POST /v1/audio/speech` and `GET /health`. Accepts text, returns WAV audio. On `agx-orin`, the Kokoro engine is used with voice aliasing (`great_sage`, `raphael`, `amy` → `af_aoede`) and custom DSP post-processing.
- **`raphael_speak.py`** – A CLI wrapper on `pi4-worker-01` that runs ONNX inference locally using `espeak-ng` for phonemization.
- **`extract_ref.sh`** – Downloads a specific YouTube segment (09:52–10:11), applies highpass/lowpass filtering and loudness normalization, producing a clean 22050 Hz mono reference clip.
- **`raphael-stt`** – A faster-whisper speech-to-text sidecar on `agx-orin`, running as a systemd service under user `maynard`.

---

## 3. How It's Deployed & Wired Together

### Deployment Playbooks

| Playbook | Target | Role |
|----------|--------|------|
| `deploy_raphael_tts_alpine.yml` | `pi4-worker-01` | Native Alpine deps via `apk`, ONNX model, CLI scripts |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Ubuntu deps via `apt`, venv with `onnxruntime-gpu`, HTTP server |
| `migrate-raphael-voice.yml` | `thinkpad-p53` → `agx-orin` | Export checkpoint, deploy fine-tuned voice, retire legacy |
| `deploy-orin-kokoro.yml` | `agx-orin` | Kokoro TTS engine with DSP pipeline |
| `deploy-orin-multimodal.yml` | `agx-orin` | Multimodal stack including STT sidecar |

### Data Flow

1. **Training** on `thinkpad-p53` produces a `.ckpt` file in `/opt/piper/piper-repo/lightning_logs/`.
2. **Export** (`migrate-raphael-voice.yml`) converts the newest checkpoint to `raphael.onnx` + `raphael.onnx.json` via `piper.train.export_onnx`.
3. **Staging** – Files are fetched to `/tmp/raphael-voice/` on the control node.
4. **Deploy** – Copied to `/opt/raphael-multimodal/tts/voices/` on `agx-orin`.
5. **Serve** – `raphael-tts` systemd unit restarts; health verified at `http://localhost:8880/health`.
6. **Retire** – Legacy `raphael-tts` services on `thinkpad-p53` and `pi4-worker-01` are stopped and disabled.

### Key Ports & Endpoints

- **Port 8880** – TTS HTTP API (`/v1/audio/speech`, `/health`) on `agx-orin` and `thinkpad-p53`
- **Systemd units** – `raphael-tts` (TTS), `raphael-stt` (STT) on `agx-orin`

### Directory Layout

- `/opt/raphael-tts/` – Models, refs, output, scripts (all nodes)
- `/opt/piper/voices/` – Base ONNX model files (`thinkpad-p53`)
- `/opt/piper/venv/` – Python venv with `onnxruntime-gpu`, `numpy` (`thinkpad-p53`)
- `/opt/raphael-multimodal/tts/voices/` – Fine-tuned voice on `agx-orin`

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 02:46 AM EST.*
