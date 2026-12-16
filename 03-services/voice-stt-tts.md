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

- **`MODEL_PATH`** — `kokoro-v1.0.onnx` (the quantized Kokoro-82M model)
- **`VOICES_PATH`** — `voices-v1.0.bin` (voice embedding binary)
- **`DSP_PATH`** — `raphael_dsp.json` (custom post-processing config)

The `get_engine()` function instantiates `Kokoro(MODEL_PATH, VOICES_PATH)` on first call. The `get_dsp()` function loads the JSON DSP config. The `apply_raphael_dsp()` function takes raw audio numpy arrays and the sample rate, applies the configured DSP chain, and returns processed audio bytes. This lazy-load pattern keeps cold-start fast — the model only loads when the first synthesis request arrives.

The endpoint is exposed at `TTS_URL` (`http://orin-nano:8880/v1/audio/speech`), following the OpenAI TTS API convention.

### STT — Faster-Whisper

Faster-Whisper runs on `orin-nano` port `8001`, exposing `/v1/audio/transcriptions`. The URL is configured via the `STT_URL` environment variable in `config.py`, defaulting to `http://orin-nano.home:8001/v1/audio/transcriptions`.

### Legacy Piper TTS (Historical)

The original Piper deployment used two Ansible playbooks:

- **`deploy_raphael_tts_ubuntu.yml`** — targeted `thinkpad-p53`, installed `onnxruntime-gpu` in a venv at `/opt/piper`, downloaded the `en_US-amy-medium` voice model, and deployed a `server.py` HTTP server using `ThreadingHTTPServer` with CUDA execution provider.
- **`deploy_raphael_tts_alpine.yml`** — targeted `worker-01`, used native Alpine `apk` packages (`py3-onnxruntime`, `py3-numpy`, `espeak-ng`) for zero-compilation deployment.

Both playbooks created the directory structure under `/opt/raphael-tts` with `models/`, `refs/`, `output/`, and `scripts/` subdirectories. The Alpine variant also deployed a YouTube reference audio extractor script (`extract_ref.sh`) using `yt-dlp` and `ffmpeg` to pull and normalize a reference clip.

### Voice Fine-Tuning & Migration

The **`migrate-raphael-voice.yml`** playbook handled the full voice migration pipeline:

1. **Export** — found the latest PyTorch Lightning checkpoint on `thinkpad-p53`, exported it to `raphael.onnx` via `piper.train.export_onnx`, and fetched the artifacts to the control node.
2. **Deploy** — copied `raphael.onnx` and `raphael.onnx.json` to `agx-orin` at `/opt/raphael-multimodal/tts/voices/`, restarted the `raphael-tts` systemd service, and verified health at `http://localhost:8880/health`.
3. **Retire** — stopped and disabled the legacy `raphael-tts` service on both `thinkpad-p53` and `worker-01`.

### Nightly GPT-SoVITS Training

The **`nightly-tts-train.yml`** playbook configures autonomous voice optimization on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`
- Creates a sudoers rule (`/etc/sudoers.d/raphael-tts-train`) allowing `maynard` passwordless control of `gpt-sovits-backend` and `raphael-tts` services only
- Installs a **`raphael-tts-nightly-train.service`** (type `oneshot`) that runs the optimizer script using the GPT-SoVITS venv at `/opt/gpt-sovits/venv`
- Sets `LD_LIBRARY_PATH` to include CUDA 12.6 libraries for aarch64
- Activates a **daily 03:00 AM timer** (`raphael-tts-nightly-train.timer`)

## Deployment & Wiring

### Ports & Endpoints

| Service | Port | Endpoint Path |
|---|---|---|
| Faster-Whisper STT | `8001` | `/v1/audio/transcriptions` |
| Kokoro TTS | `8880` | `/v1/audio/speech` |
| TTS Health Check | `8880` | `/health` |

### Environment Variables (config.py)

| Variable | Default Value |
|---|---|
| `STT_URL` | `http://orin-nano.home:8001/v1/audio/transcriptions` |
| `TTS_URL` | `http://orin-nano.home:8880/v1/audio/speech` |

Both resolve through `ORIN_NANO_HOST` (default `orin-nano.home`), making them overridable via `.env`.

### Systemd Services

| Service | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `orin-nano` | long-running | manual/boot |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | 03:00 timer |
| `gpt-sovits-backend` | `orin-nano` | long-running | manual/boot |

The nightly training service runs as user `maynard` with working directory `/opt/raphael-t

---
*Curated by Raphael from Git + RAG on 2026-12-16 08:30 AM EST.*
