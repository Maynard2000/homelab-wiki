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

- **Model path**: `kokoro-v1.0.onnx` — the quantized Kokoro-82M ONNX model.
- **Voices path**: `voices-v1.0.bin` — pre-trained voice embeddings.
- **DSP config**: `raphael_dsp.json` — custom post-processing parameters (EQ, normalization, etc.).

The `get_engine()` function instantiates `Kokoro(MODEL_PATH, VOICES_PATH)` on first call. The `get_dsp()` function loads the JSON DSP config. The `apply_raphael_dsp()` function takes raw audio numpy arrays and sample rate, applies the DSP chain, and returns encoded audio bytes. This lazy pattern avoids blocking startup while ensuring the model is ready before the first synthesis request.

### STT Endpoint

Faster-Whisper runs on port `8001` and exposes an OpenAI-compatible `/v1/audio/transcriptions` endpoint. The `config.py` file defines:

```python
STT_URL = os.getenv("STT_URL", f"http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions")
TTS_URL = os.getenv("TTS_URL", f"http://{ORIN_NANO_HOST}:8880/v1/audio/speech")
```

Both URLs default to `orin-nano.home` and can be overridden via environment variables or `.env`.

### Legacy Piper Deployment

Two Ansible playbooks handle the original Piper TTS setup:

- **`deploy_raphael_tts_ubuntu.yml`** — targets Ubuntu nodes (default: `thinkpad-p53`). Installs `onnxruntime-gpu`, `espeak-ng`, `ffmpeg`, and `yt-dlp` via apt. Creates a Python venv at `/opt/piper/venv`, downloads the `en_US-amy-medium` ONNX model, and deploys a `server.py` that uses `CUDAExecutionProvider` for GPU-accelerated inference. The server converts text to phoneme IDs via `espeak-ng --ipa=3`, runs the ONNX session, and streams WAV audio.

- **`deploy_raphael_tts_alpine.yml`** — targets Alpine-based worker nodes (default: `worker-01`). Uses `apk` instead of `apt` and installs `py3-onnxruntime` and `py3-numpy` as system packages (zero C++ compilation). Deploys to `/opt/raphael-tts` with a simpler directory structure.

Both playbooks also deploy an `extract_ref.sh` script that pulls a reference audio clip from YouTube, applies highpass/lowpass filtering and loudness normalization via `ffmpeg`, and saves a clean `raphael_ref_predator.wav` for voice cloning reference.

### Voice Fine-Tuning & Migration

The **`migrate-raphael-voice.yml`** playbook orchestrates the full voice migration pipeline:

1. **Export on `thinkpad-p53`**: Finds the latest PyTorch Lightning checkpoint (`.ckpt`), exports it to `raphael.onnx` using `piper.train.export_onnx`, and copies the config JSON alongside it.
2. **Deploy to `agx-orin`**: Copies `raphael.onnx` and `raphael.onnx.json` to `/opt/raphael-multimodal/tts/voices/`, restarts the `raphael-tts` systemd service, and verifies health via `http://localhost:8880/health`.
3. **Retire legacy services**: Stops and disables `raphael-tts` on `thinkpad-p53` and `worker-01`.

### Nightly GPT-SoVITS Training

The **`nightly-tts-train.yml`** playbook configures autonomous nightly voice optimization on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`.
- Creates a sudoers rule at `/etc/sudoers.d/raphael-tts-train` allowing user `maynard` to start/stop/restart `gpt-sovits-backend` and `raphael-tts` without a password.
- Installs a `raphael-tts-nightly-train.service` (type `oneshot`) that runs the optimizer script with CUDA library paths configured via `LD_LIBRARY_PATH`.
- Activates a `raphael-tts-nightly-train.timer` scheduled for **03:00 AM daily**.

## Deployment & Wiring

### Ports & Endpoints

| Service | Port | Endpoint | Host |
|---|---|---|---|
| Faster-Whisper STT | `8001` | `/v1/audio/transcriptions` | `orin-nano` |
| Kokoro TTS | `8880` | `/v1/audio/speech` | `orin-nano` |
| Piper TTS (legacy) | `8880` | `/health` | `agx-orin` |

### Systemd Services

| Service | Type | Host | Trigger |
|---|---|---|---|
| `raphael-tts` | long-running | `agx-orin` | manual/boot |
| `raphael-tts-nightly-train` | oneshot | `orin-nano` | timer (03:00) |
| `gpt-sovits-backend` | long-running | `orin-nano` | manual/boot |

### Key Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Piper TTS + venv |
| `

---
*Curated by Raphael from Git + RAG on 2026-12-18 10:53 AM EST.*
