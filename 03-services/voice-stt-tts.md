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
- **`DSP_PATH`** → `raphael_dsp.json` — custom post-processing config

The `get_engine()` function instantiates `Kokoro(MODEL_PATH, VOICES_PATH)` on first call. The `apply_raphael_dsp()` function reads the DSP config and processes raw audio arrays before encoding to bytes. The service listens on port **8880** and exposes `/v1/audio/speech` (referenced by `TTS_URL` in `config.py`) plus a `/health` endpoint.

### Faster-Whisper STT

Faster-Whisper runs on `orin-nano` port **8001**, exposing an OpenAI-compatible `/v1/audio/transcriptions` endpoint. The URL is configured via the `STT_URL` environment variable in `config.py`, defaulting to `http://orin-nano.home:8001/v1/audio/transcriptions`.

### Legacy Piper TTS

The original Piper deployment used `en_US-amy-medium` as the base voice. Two Ansible playbooks handled deployment:

- **`deploy_raphael_tts_ubuntu.yml`** — targets Ubuntu nodes (ThinkPad P53). Installs `onnxruntime-gpu` in a venv at `/opt/piper`, downloads the ONNX model, and deploys a `server.py` that uses `CUDAExecutionProvider` with CPU fallback. Phonemization is handled by `espeak-ng`.
- **`deploy_raphael_tts_alpine.yml`** — targets Alpine-based worker nodes. Uses `py3-onnxruntime` via `apk` (zero C++ compilation), deploys to `/opt/raphael-tts`.

Both playbooks also deploy a reference audio extraction script (`extract_ref.sh`) that pulls a clip from YouTube, applies highpass/lowpass filtering and loudness normalization via `ffmpeg`, and saves a clean 22050 Hz mono WAV for voice cloning reference.

### Voice Fine-Tuning & Migration

The **`migrate-raphael-voice.yml`** playbook orchestrates the full voice migration pipeline:

1. **Export** — finds the latest PyTorch Lightning `.ckpt` on `thinkpad-p53`, exports it to `raphael.onnx` via `piper.train.export_onnx`
2. **Deploy** — copies `raphael.onnx` + `raphael.onnx.json` to `agx-orin` at `/opt/raphael-multimodal/tts/voices/`, restarts `raphael-tts`, and verifies health at `http://localhost:8880/health`
3. **Retire** — stops and disables legacy `raphael-tts` on `thinkpad-p53` and `worker-01`

### Nightly GPT-SoVITS Training

The **`nightly-tts-train.yml`** playbook configures autonomous voice optimization on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`
- Creates a sudoers rule (`/etc/sudoers.d/raphael-tts-train`) allowing `maynard` to start/stop/restart `gpt-sovits-backend` and `raphael-tts` without password
- Installs a **systemd oneshot service** (`raphael-tts-nightly-train.service`) with CUDA library paths configured via `LD_LIBRARY_PATH`
- Activates a **daily timer** at 03:00 AM (`raphael-tts-nightly-train.timer`)

## Deployment & Wiring

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8001` | Faster-Whisper STT | HTTP (OpenAI-compat) |
| `8880` | Kokoro TTS / Piper TTS | HTTP |

### Systemd Units

| Unit | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `orin-nano` | service | manual/boot |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | timer (03:00) |
| `gpt-sovits-backend` | `orin-nano` | service | manual/boot |

### Key Environment Variables (from `config.py`)

| Variable | Default | Purpose |
|---|---|---|
| `STT_URL` | `http://orin-nano.home:8001/...` | Whisper endpoint |
| `TTS_URL` | `http://orin-nano.home:8880/...` | Kokoro endpoint |

### Ansible Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper + venv |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Legacy Piper (Alpine) |
| `migrate-raphael-voice.yml` | multi-host | Export & deploy fine-tuned voice |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS nightly training |
| `deploy-orin-kokoro.yml` | `orin-nano` | Kokoro-82M

---
*Curated by Raphael from Git + RAG on 2026-12-20 07:22 AM EST.*
