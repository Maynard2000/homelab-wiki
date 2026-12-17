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

- **`get_engine()`** — instantiates `Kokoro(MODEL_PATH, VOICES_PATH)` on first call, caching the result in `_kokoro`.
- **`get_dsp()`** — reads `raphael_dsp.json` on first call, caching in `_dsp`.
- **`apply_raphael_dsp(audio, sr)`** — applies the DSP configuration (EQ, normalization, etc.) to raw audio arrays before encoding.

Model paths are templated via Ansible (`{{ kokoro_dir }}`) and resolve to `/opt/raphael-multimodal/tts/`. The endpoint is exposed at `TTS_URL` (`http://orin-nano:8880/v1/audio/speech`), configured in `config.py`.

### STT Endpoint

Faster-Whisper runs on port `8001` and exposes an OpenAI-compatible `/v1/audio/transcriptions` endpoint. The URL is set via `STT_URL` in `config.py`, defaulting to `http://orin-nano.home:8001/v1/audio/transcriptions`.

### Legacy Piper TTS (Historical)

The original Piper deployment used `en_US-amy-medium` as the base voice model. Two Ansible playbooks handled deployment:

- **`deploy_raphael_tts_ubuntu.yml`** — targets Ubuntu nodes (e.g., ThinkPad P53). Installs `onnxruntime-gpu`, `espeak-ng`, `ffmpeg`, and `yt-dlp` via apt. Creates a Python venv at `/opt/piper/venv`, downloads the ONNX model to `/opt/piper/voices/`, and deploys a `server.py` that uses `CUDAExecutionProvider` for GPU-accelerated inference.
- **`deploy_raphael_tts_alpine.yml`** — targets Alpine-based worker nodes. Uses `apk` for native packages (`py3-onnxruntime`, `py3-numpy`, `espeak-ng`) with zero C++ compilation. Deploys to `/opt/raphael-tts/` with a synthesis wrapper script.

Both playbooks also deploy an **Episode 1 YouTube reference audio extractor** (`extract_ref.sh`) that pulls a specific clip via `yt-dlp`, applies highpass/lowpass filtering and loudness normalization via `ffmpeg`, and saves a clean reference WAV for voice cloning.

### Voice Fine-Tuning & Migration

The **`migrate-raphael-voice.yml`** playbook orchestrates the full voice migration pipeline:

1. **Export** — finds the latest PyTorch Lightning checkpoint on `thinkpad-p53`, exports it to `raphael.onnx` via `piper.train.export_onnx`, and copies the config alongside.
2. **Deploy** — fetches the exported model to `ai-master` staging, then copies `raphael.onnx` + `raphael.onnx.json` to `agx-orin` at `/opt/raphael-multimodal/tts/voices/`. Restarts `raphael-tts` and verifies health at `http://localhost:8880/health`.
3. **Retire** — stops and disables legacy `raphael-tts` services on `thinkpad-p53` and `worker-01`.

### GPT-SoVITS Nightly Training

The **`nightly-tts-train.yml`** playbook configures autonomous voice optimization on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`.
- Creates a sudoers rule (`/etc/sudoers.d/raphael-tts-train`) allowing `maynard` passwordless control of `gpt-sovits-backend` and `raphael-tts` services only.
- Installs a **systemd oneshot service** (`raphael-tts-nightly-train.service`) with `LD_LIBRARY_PATH` pointing to CUDA 12.6 libraries for aarch64.
- Activates a **daily timer** at 03:00 AM via `raphael-tts-nightly-train.timer`.

## Deployment & Wiring

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8001` | Faster-Whisper STT | HTTP (OpenAI-compat) |
| `8880` | Kokoro TTS / Piper TTS | HTTP |

### Key Environment Variables (`config.py`)

| Variable | Default |
|---|---|
| `STT_URL` | `http://orin-nano.home:8001/v1/audio/transcriptions` |
| `TTS_URL` | `http://orin-nano.home:8880/v1/audio/speech` |

### Systemd Units

| Unit | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `orin-nano`, `agx-orin` | service | manual/boot |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | 03:00 timer |
| `gpt-sovits-backend` | `orin-nano` | service | manual/boot |

### Ansible Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper + venv |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Legacy Piper native |
| `migrate-raphael-voice.yml` | multi-host | Export

---
*Curated by Raphael from Git + RAG on 2026-12-16 09:20 PM EST.*
