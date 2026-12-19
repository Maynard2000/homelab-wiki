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

Two global singletons (`_kokoro`, `_dsp`) are initialized on first request via `get_engine()` and `get_dsp()`. The `apply_raphael_dsp()` function post-processes raw NumPy audio arrays through the DSP config before encoding to bytes.

### STT Endpoint

Configured in `config.py` as:

```
STT_URL = http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions
TTS_URL = http://{ORIN_NANO_HOST}:8880/v1/audio/speech
```

Both resolve to `orin-nano.home` by default. The STT service exposes an OpenAI-compatible `/v1/audio/transcriptions` endpoint powered by Faster-Whisper.

### Legacy Piper TTS (Historical)

The original Piper deployment used `en_US-amy-medium` voice model with `onnxruntime-gpu` and `espeak-ng` for phoneme conversion. A custom HTTP server (`/opt/piper/server.py`) handled synthesis via `CUDAExecutionProvider`. This was deployed via `deploy_raphael_tts_ubuntu.yml` to the ThinkPad P53 and later migrated to `agx-orin`.

### GPT-SoVITS Nightly Training

The `nightly-tts-train.yml` playbook deploys an autonomous voice optimizer to `orin-nano`:

- **Script**: `/opt/raphael-tts-dataset/train_sage/autonomous_voice_optimizer.py`
- **Virtualenv**: `/opt/gpt-sovits/venv`
- **Systemd service**: `raphael-tts-nightly-train.service` (Type=oneshot)
- **Timer**: `raphael-tts-nightly-train.timer` — fires daily at 03:00
- **Sudoers**: `/etc/sudoers.d/raphael-tts-train` grants `maynard` passwordless control over `gpt-sovits-backend` and `raphael-tts` services only

The `LD_LIBRARY_PATH` includes CUDA 12.6 libraries for aarch64, cuDSS, and cuSPARSELT.

## Deployment & Wiring

### Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-kokoro.yml` | `orin-nano` | Deploy Kokoro-82M sidecar |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper TTS + venv |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Native Alpine Piper TTS |
| `migrate-raphael-voice.yml` | `thinkpad-p53` → `agx-orin` | Export fine-tuned ONNX voice |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS nightly training |

### Voice Migration Flow (`migrate-raphael-voice.yml`)

1. **Find** the newest `.ckpt` checkpoint on `thinkpad-p53` (excluding base model)
2. **Export** to `raphael.onnx` via `piper.train.export_onnx`
3. **Fetch** ONNX + JSON config to `ai-master` staging (`/tmp/raphael-voice/`)
4. **Deploy** to `agx-orin` at `/opt/raphael-multimodal/tts/voices/`
5. **Restart** `raphael-tts` service and verify health at `http://localhost:8880/health`
6. **Retire** legacy services on `thinkpad-p53` and `worker-01`

### Systemd Services

| Service | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `orin-nano` / `agx-orin` | long-running | Manual/boot |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | Timer (03:00) |
| `gpt-sovits-backend` | `orin-nano` | long-running | Manual/boot |

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8001` | Faster-Whisper STT | HTTP (OpenAI-compat) |
| `8880` | Kokoro TTS / Piper TTS | HTTP |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **STT** | Speech-to-Text — converting audio to written text |
| **TTS** | Text-to-Speech — converting written text to audio |
| **ONNX** | Open Neural Network Exchange — an open format for representing ML models, enabling cross-platform inference |
| **DSP** | Digital Signal Processing — post-processing audio (filtering, normalization, effects) |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and GPU programming model |
| **FastAPI** | A modern Python web framework for building APIs, used here to serve TTS over HTTP |
| **PyTorch Lightning** | A

---
*Curated by Raphael from Git + RAG on 2026-12-19 01:22 AM EST.*
