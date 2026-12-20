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
- **`apply_raphael_dsp(audio, sr)`** — post-processes raw NumPy audio arrays through the DSP config before encoding to bytes.

Model paths are templated via Ansible (`{{ kokoro_dir }}`) and resolve to `/opt/raphael-multimodal/tts/`:

| File | Purpose |
|---|---|
| `kokoro-v1.0.onnx` | Quantized Kokoro-82M model |
| `voices-v1.0.bin` | Voice embedding binary |
| `raphael_dsp.json` | Custom DSP post-processing |

The service listens on port **8880** and exposes `/v1/audio/speech` (referenced by `TTS_URL` in `config.py`) and a `/health` endpoint.

### Faster-Whisper STT

Faster-Whisper runs on `orin-nano` at port **8001**, exposing an OpenAI-compatible `/v1/audio/transcriptions` endpoint. The URL is configured via the `STT_URL` environment variable in `config.py`, defaulting to `http://orin-nano.home:8001/v1/audio/transcriptions`.

### Legacy Piper TTS

The original Piper-based TTS was deployed via two Ansible playbooks:

- **`deploy_raphael_tts_ubuntu.yml`** — targets Ubuntu nodes (default: `thinkpad-p53`). Installs `onnxruntime-gpu`, `espeak-ng`, `ffmpeg`, and `yt-dlp` via apt. Creates a Python venv at `/opt/piper/venv`, downloads the `en_US-amy-medium` ONNX model, and deploys a `ThreadingHTTPServer`-based synthesis server at `/opt/piper/server.py`. The server uses `CUDAExecutionProvider` with CPU fallback and converts text to phoneme IDs via `espeak-ng --ipa=3`.

- **`deploy_raphael_tts_alpine.yml`** — targets Alpine-based worker nodes (default: `worker-01`). Uses `apk` for zero-compilation native packages (`py3-onnxruntime`, `py3-numpy`, `espeak-ng`). Deploys to `/opt/raphael-tts` with a reference audio extraction script that pulls a clip from YouTube, applies highpass/lowpass filtering and loudness normalization via `ffmpeg`, and saves a clean reference WAV.

### Voice Migration Playbook

**`migrate-raphael-voice.yml`** orchestrates the fine-tuned voice lifecycle across three hosts:

1. **thinkpad-p53** — finds the latest PyTorch Lightning `.ckpt` checkpoint, exports it to `raphael.onnx` via `piper.train.export_onnx`, fetches the artifacts to `ai-master` staging, then stops and disables the legacy `raphael-tts` service.
2. **agx-orin** — copies `raphael.onnx` and `raphael.onnx.json` to `/opt/raphael-multimodal/tts/voices/`, restarts `raphael-tts`, and verifies health at `http://localhost:8880/health` with retries.
3. **worker-01** — stops and disables any remaining legacy `raphael-tts` service.

### Nightly GPT-SoVITS Training

**`nightly-tts-train.yml`** configures autonomous voice optimization on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`.
- Creates a sudoers rule (`/etc/sudoers.d/raphael-tts-train`) granting `maynard` passwordless `systemctl` control over `gpt-sovits-backend` and `raphael-tts` only.
- Installs a **`Type=oneshot`** systemd service (`raphael-tts-nightly-train.service`) with CUDA library paths set via `LD_LIBRARY_PATH` for CUDSS, CUSPARSELT, and CUDA 12.6 on aarch64.
- Activates a **daily 03:00 AM timer** (`raphael-tts-nightly-train.timer`).

## Deployment & Wiring

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8001` | Faster-Whisper STT | HTTP (OpenAI-compat) |
| `8880` | Kokoro TTS / Piper TTS | HTTP |

### Environment Variables (`config.py`)

| Variable | Default |
|---|---|
| `STT_URL` | `http://orin-nano.home:8001/v1/audio/transcriptions` |
| `TTS_URL` | `http://orin-nano.home:8880/v1/audio/speech` |

### Systemd Units

| Unit | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `orin-nano`, `agx-orin` | long-running | manual/boot |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | 03:00 timer |
| `gpt-sovits-backend` | `orin-nano` | long-running | manual/boot |

### Ansible Playbooks

| Playbook

---
*Curated by Raphael from Git + RAG on 2026-12-20 08:52 AM EST.*
