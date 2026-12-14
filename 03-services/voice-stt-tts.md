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

- **`MODEL_PATH`** → `kokoro-v1.0.onnx` — the quantized Kokoro-82M model
- **`VOICES_PATH`** → `voices-v1.0.bin` — pre-built voice embeddings
- **`DSP_PATH`** → `raphael_dsp.json` — custom post-processing config (EQ, normalization, etc.)

The `get_engine()` and `get_dsp()` functions use a singleton pattern: on first call they load the model/config into module-level globals (`_kokoro`, `_dsp`), then return the cached instance on subsequent requests. The `apply_raphael_dsp()` function takes raw NumPy audio arrays and the sample rate, applies the DSP chain from the JSON config, and returns encoded audio bytes.

The endpoint is exposed at `TTS_URL` (`http://orin-nano:8880/v1/audio/speech`), following the OpenAI TTS API convention so Raphael's tooling can call it interchangeably.

### Faster-Whisper STT

Faster-Whisper runs on `orin-nano` port `8001`, exposing `/v1/audio/transcriptions`. It accepts audio input and returns text — the inverse of TTS. The URL is configured via the `STT_URL` environment variable in `config.py`.

### Legacy Piper TTS

The original Piper-based TTS used `en_US-amy-medium` as its base voice. Deployment playbooks exist for both Ubuntu (`deploy_raphael_tts_ubuntu.yml`) and Alpine (`deploy_raphael_tts_alpine.yml`), installing `onnxruntime`, `espeak-ng`, and `ffmpeg` as dependencies. The Ubuntu variant creates a Python venv at `/opt/piper` with `onnxruntime-gpu` and runs a `ThreadingHTTPServer` that loads the ONNX model with `CUDAExecutionProvider`. The Alpine variant uses native `apk` packages (`py3-onnxruntime`, `py3-numpy`) for zero-compilation deployment.

A custom "Raphael" voice was fine-tuned from the Amy base using PyTorch Lightning on the ThinkPad P53, then exported to ONNX via `migrate-raphael-voice.yml`. That playbook finds the latest `.ckpt` checkpoint, exports it with `piper.train.export_onnx`, fetches the artifacts to the control node, and deploys `raphael.onnx` + `raphael.onnx.json` to `agx-orin` at `/opt/raphael-multimodal/tts/voices/`. It also stops and disables the legacy `raphael-tts` systemd service on both `thinkpad-p53` and `worker-01`.

### GPT-SoVITS Nightly Training

The `nightly-tts-train.yml` playbook configures autonomous voice optimization on `orin-nano`. It deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`, running under a dedicated systemd oneshot service (`raphael-tts-nightly-train.service`) triggered daily at 03:00 via `raphael-tts-nightly-train.timer`. The service runs as user `maynard` with CUDA library paths pointing into the GPT-SoVITS venv at `/opt/gpt-sovits/venv`. A sudoers rule (`/etc/sudoers.d/raphael-tts-train`) grants passwordless `systemctl` control over `gpt-sovits-backend` and `raphael-tts` services only.

## Deployment & Wiring

### Ports & Endpoints

| Endpoint | Port | Protocol |
|---|---|---|
| STT (Faster-Whisper) | `8001` | HTTP REST |
| TTS (Kokoro-82M) | `8880` | HTTP REST |
| TTS health check | `8880/health` | HTTP GET |

### Key Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper TTS server |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Alpine Piper TTS |
| `migrate-raphael-voice.yml` | `p53` → `agx-orin` | Export & deploy fine-tuned voice |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS nightly training |

### Systemd Services

- **`raphael-tts`** — the TTS HTTP server (runs on `agx-orin` as legacy, now superseded by Kokoro on `orin-nano`)
- **`raphael-tts-nightly-train.service`** — oneshot unit on `orin-nano`, triggered by `raphael-tts-nightly-train.timer` at 03:00 daily
- **`gpt-sovits-backend`** — GPT-SoVITS inference backend, controllable via sudoers

### Environment Variables (from `config.py`)

```
STT_URL = http://orin-nano.home:8001/v1/audio/transcriptions
TTS_URL = http://orin-nano.home:8880/v1/audio/speech
```

Both default to `orin-nano.home` and can be overridden via `.env`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **STT** | Speech-to-Text — converting spoken

---
*Curated by Raphael from Git + RAG on 2026-12-14 06:16 PM EST.*
