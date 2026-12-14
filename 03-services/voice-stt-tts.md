# Speech-to-Text (STT) & Text-to-Speech (TTS)

## Purpose & Architecture

The homelab's voice pipeline gives Raphael the ability to **listen** (STT) and **speak** (TTS). Both capabilities run on the Orin Nano (`orin-nano` / `192.168.1.116`), leveraging its CUDA-accelerated ARM GPU for real-time inference. The stack comprises one STT service and a layered TTS evolution:

| Service | Engine | Port | Host |
|---|---|---|---|
| STT | Faster-Whisper | `8001` | `orin-nano` (`192.168.1.116`) |
| TTS (primary) | Kokoro-82M ONNX | `8880` | `orin-nano` (`192.168.1.116`) |
| TTS (legacy) | Piper ONNX | `8880` | `agx-orin` |
| TTS (training) | GPT-SoVITS | — | `orin-nano` (`192.168.1.116`) |

**Faster-Whisper** handles STT at `STT_URL` (`http://orin-nano:8001/v1/audio/transcriptions`), exposing an OpenAI-compatible transcription endpoint.

The **Kokoro-82M** sidecar is the current production TTS engine. It's a FastAPI app that loads a quantized ONNX model (`kokoro-v1.0.onnx`) with a voices binary (`voices-v1.0.bin`) and applies custom DSP post-processing via `raphael_dsp.json` before returning audio bytes. The engine and DSP config are lazily loaded on first request to minimize startup time.

The **voice evolution** tells the story: the lab started with **Piper** (a lightweight ONNX TTS using `en_US-amy-medium`), fine-tuned a custom "Raphael" voice via PyTorch Lightning on the ThinkPad P53, exported it to ONNX, and deployed it to the AGX Orin. That legacy service has since been superseded by Kokoro-82M on the Orin Nano, with **GPT-SoVITS** running nightly autonomous training to further refine voice quality.

## Configuration & Components

### Kokoro TTS Sidecar (Primary)

The Kokoro server lives at `/opt/raphael-multimodal/tts`. It's a FastAPI application with lazy-loaded globals:

- **Model**: `kokoro-v1.0.onnx` — the quantized Kokoro-82M ONNX graph
- **Voices**: `voices-v1.0.bin` — pre-trained voice embeddings
- **DSP config**: `raphael_dsp.json` — custom post-processing (EQ, normalization)
- **Engine init**: `Kokoro(MODEL_PATH, VOICES_PATH)` via `kokoro_onnx`
- **Endpoint**: `TTS_URL` at `http://orin-nano:8880/v1/audio/speech`

The `apply_raphael_dsp()` function reads the DSP JSON config and processes raw audio arrays before encoding to bytes, giving Raphael a distinct tonal character.

### STT — Faster-Whisper

Faster-Whisper runs on `orin-nano` port `8001`, exposing `/v1/audio/transcriptions`. The URL is configured in `config.py` as:

```
STT_URL = http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions
```

This provides an OpenAI-compatible API, making it a drop-in replacement for cloud STT services.

### Legacy Piper TTS

The original Piper deployment used `en_US-amy-medium` as a base voice. The `migrate-raphael-voice.yml` playbook fine-tuned this on the ThinkPad P53 using PyTorch Lightning, exported the checkpoint to `raphael.onnx`, and deployed it to `agx-orin` at `/opt/raphael-multimodal/tts/voices/`. The legacy `raphael-tts` systemd service on `agx-orin` listens on port `8880` with a `/health` endpoint.

### GPT-SoVITS Nightly Training

An autonomous voice optimizer runs nightly at **03:00 AM** on `orin-nano` via the `raphael-tts-nightly-train` systemd timer. The training script (`autonomous_voice_optimizer.py`) lives at `/opt/raphael-tts-dataset/train_sage/` and uses a dedicated Python venv at `/opt/gpt-sovits/venv` with CUDA library paths configured for the ARM GPU.

## Deployment & Wiring

### Key Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Initial Piper setup |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Alpine native ONNX TTS |
| `migrate-raphael-voice.yml` | `thinkpad-p53` → `agx-orin` | Voice export & deploy |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS nightly timer |
| `deploy-orin-kokoro.yml` | `orin-nano` | Kokoro-82M sidecar |

### Systemd Services

- **`raphael-tts`** — the TTS HTTP server (Piper legacy on `agx-orin`, Kokoro on `orin-nano`)
- **`raphael-tts-nightly-train.timer`** — triggers `raphael-tts-nightly-train.service` daily at 03:00
- **`gpt-sovits-backend`** — GPT-SoVITS inference backend

### Sudoers & Permissions

The `nightly-tts-train.yml` playbook installs a sudoers drop-in at `/etc/sudoers.d/raphael-tts-train`, granting `maynard` passwordless `systemctl` control over `gpt-sovits-backend` and `raphael-tts` only — a tight security boundary.

### Port Summary

| Port | Service | Protocol |
|---|---|---|
| `8001` | Faster-Whisper STT | HTTP |
| `8880` | Kokoro / Piper TTS | HTTP |

### Directory Layout (orin-nano)

- `/opt/raphael-multimodal/tts/` — Kokoro sidecar + voices
- `/opt/gpt-sovits/venv/` — GPT-SoVITS Python environment
- `/opt/raphael-tts-dataset/train_sage/` — nightly training scripts

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **STT** | Speech-to-Text — converting audio recordings into written text |
| **TTS** | Text-to-Speech — synthesizing spoken audio from written text |
| **ONNX** | Open Neural Network Exchange — an open format for representing ML models, enabling cross-platform inference |
| **DSP** | Digital Signal Processing — post-processing audio (EQ, normalization, filtering) |
| **CUDA** | NVIDIA's parallel computing platform and GPU acceleration API |
| **FastAPI** | A modern Python web framework for building APIs, used here to serve TTS/STT endpoints |
| **GPT-SoVITS** | A voice cloning and TTS model that can generate speech from short voice samples |
| **Piper** | A lightweight, fast local TTS engine using ONNX models |
| **Kokoro-82M** | A compact 82-million-parameter TTS model offering high-quality speech synthesis |
| **Faster-Whisper** | An optimized implementation of OpenAI's Whisper model for fast STT inference |
| **PyTorch Lightning** | A high-level PyTorch framework for structured, reproducible

---
*Curated by Raphael from Git + RAG on 2026-12-13 10:33 PM EST.*
