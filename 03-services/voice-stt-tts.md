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

- **Model**: `kokoro-v1.0.onnx` — the quantized Kokoro-82M ONNX graph.
- **Voices**: `voices-v1.0.bin` — pre-trained voice embeddings.
- **DSP**: `raphael_dsp.json` — custom post-processing config (EQ, normalization, etc.) applied via `apply_raphael_dsp()`.

The `get_engine()` and `get_dsp()` functions use a singleton pattern — the model and DSP config are loaded once on first request and cached in module-level globals (`_kokoro`, `_dsp`). This avoids holding GPU memory during idle periods.

The TTS endpoint is exposed at `TTS_URL` (`http://orin-nano:8880/v1/audio/speech`), following the OpenAI-compatible speech API convention.

### Faster-Whisper STT

Faster-Whisper runs on `orin-nano` port `8001`, exposing `/v1/audio/transcriptions`. The URL is configured via the `STT_URL` environment variable in `config.py`, defaulting to `http://orin-nano.home:8001/v1/audio/transcriptions`.

### Legacy Piper TTS

The original Piper deployment used `en_US-amy-medium` as the base voice model. A fine-tuned "Raphael" voice was trained on the ThinkPad P53 using PyTorch Lightning, exported to ONNX via `migrate-raphael-voice.yml`, and deployed to `agx-orin` at `/opt/raphael-multimodal/tts/voices/raphael.onnx`. The legacy `raphael-tts` systemd service on `agx-orin` has been stopped and disabled. Legacy services on `worker-01` and `thinkpad-p53` were also retired.

### GPT-SoVITS Nightly Training

An autonomous voice optimizer runs nightly on `orin-nano` via the `raphael-tts-nightly-train` systemd oneshot service, triggered by a timer at **03:00 AM daily**. It executes `autonomous_voice_optimizer.py` from `/opt/raphael-tts-dataset/train_sage/` using the GPT-SoVITS virtual environment at `/opt/gpt-sovits/venv`. The service requires CUDA library paths for the ARM aarch64 platform and has passwordless sudo access scoped to only `gpt-sovits-backend` and `raphael-tts` systemctl commands.

## Deployment & Wiring

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8001` | Faster-Whisper STT | HTTP |
| `8880` | Kokoro TTS (primary) | HTTP |

### Key Environment Variables (config.py)

| Variable | Default |
|---|---|
| `STT_URL` | `http://orin-nano.home:8001/v1/audio/transcriptions` |
| `TTS_URL` | `http://orin-nano.home:8880/v1/audio/speech` |

### Systemd Services

| Service | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | 03:00 timer |
| `raphael-tts` | `agx-orin` | (legacy) | disabled |

### Ansible Playbooks

| Playbook | Purpose |
|---|---|
| `deploy_raphael_tts_ubuntu.yml` | Initial Piper TTS on Ubuntu nodes |
| `deploy_raphael_tts_alpine.yml` | Native Alpine ONNX Piper TTS |
| `migrate-raphael-voice.yml` | Export fine-tuned voice, deploy to AGX Orin |
| `nightly-tts-train.yml` | GPT-SoVITS nightly optimizer on Orin Nano |
| `deploy-orin-kokoro.yml` | Kokoro-82M sidecar deployment |

The `migrate-raphael-voice.yml` playbook is a three-stage pipeline: it finds the latest Lightning checkpoint on `thinkpad-p53`, exports it to ONNX, fetches artifacts to `ai-master` staging, then copies them to `agx-orin` and restarts the TTS service with a health check at `http://localhost:8880/health`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio. |
| **ONNX** | Open Neural Network Exchange — an open format for representing machine learning models, enabling cross-platform inference without framework dependencies. |
| **DSP** | Digital Signal Processing — post-processing audio (e.g., equalization, normalization) to improve quality. |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's platform for GPU-accelerated computing. |
| **ARM** | A processor architecture (unlike x86) used in embedded and mobile devices; the Orin Nano uses ARM. |
| **FastAPI** | A modern Python web framework for building APIs, used here to serve TTS over HTTP. |
| **Singleton** | A design pattern where a resource (like a model) is created once and reused, avoiding redundant loading. |
| **Lazy Loading** | Deferring initialization of a resource until it's actually needed, reducing startup

---
*Curated by Raphael from Git + RAG on 2026-12-15 01:27 PM EST.*
