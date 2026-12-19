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

- **`MODEL_PATH`** — `/opt/raphael-multimodal/tts/kokoro-v1.0.onnx`
- **`VOICES_PATH`** — `/opt/raphael-multimodal/tts/voices-v1.0.bin`
- **`DSP_PATH`** — `/opt/raphael-multimodal/tts/raphael_dsp.json`

On first request, `get_engine()` instantiates `Kokoro(MODEL_PATH, VOICES_PATH)` and `get_dsp()` loads the JSON DSP config. The `apply_raphael_dsp()` function post-processes raw audio arrays before encoding to bytes.

### STT Endpoint

Configured via `config.py`:

```
STT_URL = http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions
TTS_URL = http://{ORIN_NANO_HOST}:8880/v1/audio/speech
```

Both resolve to `orin-nano.home` by default. The STT service exposes an OpenAI-compatible `/v1/audio/transcriptions` endpoint powered by Faster-Whisper.

### Legacy Piper TTS

The original Piper deployment used `en_US-amy-medium` as the base voice model. A custom Raphael voice was fine-tuned on the ThinkPad P53 using PyTorch Lightning, exported to ONNX via `piper.train.export_onnx`, and deployed to `agx-orin` at `/opt/raphael-multimodal/tts/voices/raphael.onnx`. The legacy `raphael-tts` systemd service on `agx-orin` and `worker-01` has been stopped and disabled.

### GPT-SoVITS Nightly Training

The autonomous voice optimizer runs on `orin-nano` via a systemd oneshot service triggered by a daily timer at **03:00 AM**. Key details:

- **Virtualenv**: `/opt/gpt-sovits/venv`
- **Training directory**: `/opt/raphael-tts-dataset/train_sage`
- **Script**: `autonomous_voice_optimizer.py`
- **CUDA libraries**: Resolved via `LD_LIBRARY_PATH` pointing to CUDA 12.6 aarch64 paths

A sudoers drop-in (`/etc/sudoers.d/raphael-tts-train`) grants `maynard` passwordless control over `gpt-sovits-backend` and `raphael-tts` services only.

## Deployment & Wiring

### Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper setup |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Native Alpine Piper |
| `migrate-raphael-voice.yml` | `thinkpad-p53` → `agx-orin` | Voice export & deploy |
| `deploy-orin-kokoro.yml` | `orin-nano` | Kokoro-82M sidecar |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS training |

### Systemd Services

| Service | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `agx-orin` | long-running | Manual/legacy |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | Timer 03:00 |
| `gpt-sovits-backend` | `orin-nano` | long-running | Manual |

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8001` | Faster-Whisper STT | HTTP |
| `8880` | Kokoro TTS / Piper TTS | HTTP |

### Migration Flow

The `migrate-raphael-voice.yml` playbook executes a three-host pipeline:

1. **thinkpad-p53** — Finds the latest Lightning checkpoint, exports to `raphael.onnx`, fetches artifacts to `/tmp/raphael-voice/`
2. **agx-orin** — Copies ONNX model + config to voices directory, restarts `raphael-tts`, verifies health at `http://localhost:8880/health`
3. **worker-01** — Stops and disables legacy `raphael-tts` service

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **STT** | Speech-to-Text — converting audio to written text |
| **TTS** | Text-to-Speech — converting written text to audio |
| **ONNX** | Open Neural Network Exchange — an open format for representing ML models, enabling cross-platform inference |
| **DSP** | Digital Signal Processing — post-processing audio (filtering, normalization, effects) |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and GPU programming model |
| **FastAPI** | A modern Python web framework for building APIs with automatic docs and async support |
| **Faster-Whisper** | An optimized implementation of OpenAI's Whisper speech recognition model |
| **Kokoro-82M** | A compact 82-million-parameter TTS model designed for efficient inference |
| **Piper** | A lightweight, fast local TTS engine using ONNX models |
| **GPT-SoVITS** | A voice cloning and TTS system combining GPT-style generation with SoVITS architecture

---
*Curated by Raphael from Git + RAG on 2026-12-18 07:51 PM EST.*
