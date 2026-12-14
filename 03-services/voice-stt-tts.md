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
| `kokoro-v1.0.onnx` | Quantized TTS model weights |
| `voices-v1.0.bin` | Voice embedding binary |
| `raphael_dsp.json` | Custom DSP post-processing config |

The `apply_raphael_dsp()` function takes raw numpy audio and sample rate, applies the DSP config, and returns processed audio bytes. The service exposes a `/health` endpoint for readiness checks.

### Faster-Whisper STT

Configured via `STT_URL` in `config.py`, defaulting to `http://orin-nano.home:8001/v1/audio/transcriptions`. This is an OpenAI-compatible endpoint, meaning any client that supports the OpenAI audio transcription API can consume it directly.

### Legacy Piper TTS

The original Piper deployment used `en_US-amy-medium` as the base voice model. The `deploy_raphael_tts_ubuntu.yml` playbook set up a full pipeline on the ThinkPad P53:

- **Directory**: `/opt/piper` with voices in `/opt/piper/voices/`
- **Dependencies**: `onnxruntime-gpu`, `espeak-ng`, `ffmpeg`, `numpy`
- **Server**: A `ThreadingHTTPServer`-based Python HTTP server using `CUDAExecutionProvider` for GPU-accelerated inference
- **Phoneme conversion**: `espeak-ng` with `--ipa=3` flag for phoneme ID mapping

The Alpine variant (`deploy_raphael_tts_alpine.yml`) deployed a lighter version on worker nodes using `py3-onnxruntime` via `apk` with zero C++ compilation.

### Voice Fine-Tuning & Migration

The `migrate-raphael-voice.yml` playbook handles the full voice lifecycle:

1. **Export** — Finds the latest PyTorch Lightning `.ckpt` on `thinkpad-p53`, exports to `raphael.onnx` via `piper.train.export_onnx`
2. **Deploy** — Copies `raphael.onnx` + `raphael.onnx.json` to `agx-orin` at `/opt/raphael-multimodal/tts/voices/`
3. **Verify** — Hits `http://localhost:8880/health` with retries until HTTP 200
4. **Retire** — Stops and disables legacy `raphael-tts` services on `thinkpad-p53` and `worker-01`

### GPT-SoVITS Nightly Training

The `nightly-tts-train.yml` playbook configures autonomous voice optimization on `orin-nano`:

- **Script**: `autonomous_voice_optimizer.py` deployed to `/opt/raphael-tts-dataset/train_sage/`
- **Virtualenv**: `/opt/gpt-sovits/venv`
- **Systemd service**: `raphael-tts-nightly-train.service` (type `oneshot`)
- **Timer**: `raphael-tts-nightly-train.timer` fires daily at **03:00 AM**
- **CUDA libs**: `LD_LIBRARY_PATH` includes CUDA 12.6 paths for aarch64

A sudoers rule (`/etc/sudoers.d/raphael-tts-train`) grants `maynard` passwordless `systemctl` control over `gpt-sovits-backend` and `raphael-tts` services only.

## Deployment & Wiring

### Ports & Endpoints

| Service | Port | Endpoint |
|---|---|---|
| Faster-Whisper STT | `8001` | `/v1/audio/transcriptions` |
| Kokoro TTS | `8880` | `/v1/audio/speech` |
| TTS Health | `8880` | `/health` |

### Systemd Services

| Unit | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `orin-nano` | service | Manual/boot |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | Timer 03:00 |
| `gpt-sovits-backend` | `orin-nano` | service | Manual/boot |

### Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Full Piper TTS + training |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Lightweight Alpine TTS |
| `migrate-raphael-voice.yml` | `thinkpad-p53` → `agx-orin` | Export & deploy voice |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS nightly training |
| `deploy-orin-kokoro.yml` | `orin-nano` | Kokoro-82M sidecar |

### Config.py Integration

Both services are wired into the central `config.py` via environment variables:

- `STT_URL` → `http://orin-nano.home:8001/v1/audio/transcriptions`
- `TTS_URL` → `http://orin-nano.home:8880/v1/audio/speech`

These

---
*Curated by Raphael from Git + RAG on 2026-12-14 01:49 PM EST.*
