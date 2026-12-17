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

- **`_kokoro`** — instantiated on first request via `Kokoro(MODEL_PATH, VOICES_PATH)`
- **`_dsp`** — loaded from `raphael_dsp.json` on first request

Key paths:

| File | Purpose |
|---|---|
| `kokoro-v1.0.onnx` | Quantized model weights |
| `voices-v1.0.bin` | Voice embedding binary |
| `raphael_dsp.json` | Custom DSP post-processing |

The `apply_raphael_dsp(audio, sr)` function takes raw NumPy audio and applies the DSP config before encoding to bytes. The endpoint is exposed at `TTS_URL` (`http://orin-nano:8880/v1/audio/speech`).

### STT Endpoint

Configured via `config.py`:

```
STT_URL = http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions
```

This follows the OpenAI Whisper API contract, making it a drop-in replacement for any client expecting that schema.

### Legacy Piper TTS (Historical)

The original Piper deployment used `en_US-amy-medium` voice model with `onnxruntime` (CUDA provider preferred, CPU fallback). A custom `raphael_speak.py` wrapper handled phoneme conversion via `espeak-ng` and inference via ONNX Runtime. The server ran as a `ThreadingHTTPServer` on port `8880`.

### GPT-SoVITS Nightly Training

An autonomous voice optimizer runs nightly at **03:00 AM** on `orin-nano` via a systemd oneshot service (`raphael-tts-nightly-train.service`). It uses a dedicated virtualenv at `/opt/gpt-sovits/venv` with CUDA library paths configured for aarch64. The training script (`autonomous_voice_optimizer.py`) lives at `/opt/raphael-tts-dataset/train_sage/`.

## Deployment & Wiring

### Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper setup |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Native Alpine Piper |
| `migrate-raphael-voice.yml` | `thinkpad-p53` → `agx-orin` | Export & deploy fine-tuned voice |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS nightly training |
| `deploy-orin-kokoro.yml` | `orin-nano` | Kokoro-82M sidecar |

### Systemd Services

| Service | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `agx-orin` | long-running | Manual/health |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | Timer 03:00 |
| `gpt-sovits-backend` | `orin-nano` | long-running | Manual |

The nightly training service grants `maynard` passwordless `systemctl` control over only `gpt-sovits-backend` and `raphael-tts` via `/etc/sudoers.d/raphael-tts-train`.

### Voice Migration Flow

The `migrate-raphael-voice.yml` playbook executes a three-host pipeline:

1. **thinkpad-p53** — finds the latest Lightning `.ckpt`, exports to `raphael.onnx` via `piper.train.export_onnx`, fetches artifacts to `/tmp/raphael-voice/`
2. **agx-orin** — copies ONNX model + config to `/opt/raphael-multimodal/tts/voices/`, restarts `raphael-tts`, verifies health at `http://localhost:8880/health`
3. **worker-01** — stops and disables legacy `raphael-tts` service (cleanup)

### Port Summary

| Port | Service | Protocol |
|---|---|---|
| `8001` | Faster-Whisper STT | HTTP (OpenAI-compat) |
| `8880` | Kokoro TTS / Piper TTS | HTTP |

Both services are accessed internally via hostname (`orin-nano.home`) and are not exposed externally.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **STT** | Speech-to-Text — converting audio input into written text transcription |
| **TTS** | Text-to-Speech — converting written text into synthesized audio output |
| **ONNX** | Open Neural Network Exchange — an open format for representing trained ML models, enabling cross-platform inference |
| **DSP** | Digital Signal Processing — post-processing audio (filtering, normalization, effects) after model generation |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and GPU acceleration API |
| **FastAPI** | A modern Python web framework for building APIs with automatic docs and async support |
| **PyTorch Lightning** | A lightweight PyTorch wrapper that organizes training code into reusable modules |
| **GPT-SoVITS** | A voice cloning/TTS model that can generate speech from short audio samples |
| **Piper** | A fast, local neural TTS engine optimized for edge/embedded devices |
| **Kokoro-82M** | A compact

---
*Curated by Raphael from Git + RAG on 2026-12-17 09:58 AM EST.*
