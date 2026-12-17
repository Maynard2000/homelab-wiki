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

- **Model path:** `kokoro-v1.0.onnx` — the quantized Kokoro-82M ONNX model
- **Voices path:** `voices-v1.0.bin` — pre-built voice embeddings
- **DSP config:** `raphael_dsp.json` — custom post-processing parameters (EQ, normalization, etc.)

The `get_engine()` and `get_dsp()` functions use a global-singleton pattern: on first call they load the model/config into `_kokoro` and `_dsp`, then return the cached instance on subsequent requests. The `apply_raphael_dsp()` function takes raw NumPy audio arrays and the sample rate, applies the DSP chain, and returns encoded audio bytes.

The endpoint is exposed at `TTS_URL` (`http://orin-nano:8880/v1/audio/speech`), configured in `config.py` via environment variable.

### STT Service

Faster-Whisper runs on port `8001` on the Orin Nano, exposing an OpenAI-compatible `/v1/audio/transcriptions` endpoint. The URL is set via `STT_URL` in `config.py`, defaulting to `http://orin-nano.home:8001/v1/audio/transcriptions`.

### Legacy Piper TTS

The original Piper-based TTS used `en_US-amy-medium` as the base voice model. Deployment playbooks exist for both Ubuntu (`deploy_raphael_tts_ubuntu.yml`) and Alpine (`deploy_raphael_tts_alpine.yml`):

- **Ubuntu (ThinkPad P53):** Installs `onnxruntime-gpu` in a venv at `/opt/piper/venv`, downloads the ONNX model to `/opt/piper/voices/`, and runs a `ThreadingHTTPServer` with CUDA execution provider for GPU-accelerated inference.
- **Alpine (worker-01):** Uses native `py3-onnxruntime` packages (zero C++ compilation), installs to `/opt/raphael-tts/`, and deploys a synthesis wrapper script.

Both playbooks also deploy a reference audio extractor (`extract_ref.sh`) that pulls a specific YouTube clip via `yt-dlp`, applies highpass/lowpass filtering and loudness normalization via `ffmpeg`, and saves a clean reference WAV for voice cloning.

### Voice Fine-Tuning & Migration

The `migrate-raphael-voice.yml` playbook handles the full voice migration pipeline:

1. **Export on ThinkPad P53:** Finds the latest PyTorch Lightning checkpoint (`.ckpt`), exports it to `raphael.onnx` using Piper's `export_onnx` module, and fetches the artifacts to the control node.
2. **Deploy to AGX Orin:** Copies `raphael.onnx` and `raphael.onnx.json` to `/opt/raphael-multimodal/tts/voices/`, restarts the `raphael-tts` systemd service, and verifies health at `http://localhost:8880/health`.
3. **Retire legacy services:** Stops and disables `raphael-tts` on both ThinkPad P53 and worker-01.

### Nightly GPT-SoVITS Training

The `nightly-tts-train.yml` playbook configures autonomous voice optimization on the Orin Nano:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`
- Uses a venv at `/opt/gpt-sovits/venv` with CUDA library paths configured via `LD_LIBRARY_PATH`
- Runs as a `oneshot` systemd service (`raphael-tts-nightly-train.service`) triggered by a daily timer at **03:00 AM**
- Grants `maynard` passwordless `systemctl` access for `gpt-sovits-backend` and `raphael-tts` services only (scoped via `/etc/sudoers.d/raphael-tts-train`)

## Deployment & Wiring

### Ports & Endpoints

| Service | Port | Endpoint | Host |
|---|---|---|---|
| STT (Faster-Whisper) | `8001` | `/v1/audio/transcriptions` | `orin-nano` |
| TTS (Kokoro-82M) | `8880` | `/v1/audio/speech` | `orin-nano` |
| TTS Health Check | `8880` | `/health` | `orin-nano` |

### Systemd Services

| Service | Type | Trigger | Host |
|---|---|---|---|
| `raphael-tts` | long-running | manual/boot | `orin-nano`, `agx-orin` |
| `raphael-tts-nightly-train` | oneshot | timer (03:00) | `orin-nano` |
| `gpt-sovits-backend` | long-running | manual/boot | `orin-nano` |

### Key Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_raphael_tts_ubuntu.yml` | ThinkPad P53 | Legacy Piper TTS server |
| `deploy_raphael_tts_alpine.yml` | worker-01 | Native Alpine Piper TTS |
| `migrate-raphael-voice.yml` | P53 → AGX Orin | Export & deploy fine-tuned voice |
| `nightly-tts-train.yml` | Orin Nano | GPT-SoVITS nightly training |
| `deploy-orin-kokoro.yml` | Orin Nano | Kok

---
*Curated by Raphael from Git + RAG on 2026-12-17 12:25 PM EST.*
