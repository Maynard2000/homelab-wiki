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

- **`MODEL_PATH`** — `kokoro-v1.0.onnx` (the quantized model weights)
- **`VOICES_PATH`** — `voices-v1.0.bin` (voice embedding binary)
- **`DSP_PATH`** — `raphael_dsp.json` (custom post-processing config)

The `get_engine()` function instantiates `Kokoro(MODEL_PATH, VOICES_PATH)` on first call. The `get_dsp()` function reads the JSON DSP config. The `apply_raphael_dsp()` function takes raw numpy audio and a sample rate, applies the DSP chain, and returns encoded audio bytes. The endpoint is exposed at `TTS_URL` (`http://orin-nano:8880/v1/audio/speech`).

### STT Endpoint

Configured via `STT_URL` in `config.py`, defaulting to `http://orin-nano.home:8001/v1/audio/transcriptions`. This follows the OpenAI Whisper API convention, making it a drop-in replacement for any client expecting that interface.

### Legacy Piper TTS (Historical)

Two Ansible playbooks deployed Piper-based TTS:

- **`deploy_raphael_tts_ubuntu.yml`** — targets Ubuntu nodes (e.g., ThinkPad P53). Installs `onnxruntime-gpu`, `espeak-ng`, and `ffmpeg` via apt. Creates a Python venv at `/opt/piper/venv`, downloads the `en_US-amy-medium` ONNX model, and deploys a `server.py` that runs an ONNX inference session with `CUDAExecutionProvider` fallback to `CPUExecutionProvider`. Phonemization uses `espeak-ng --ipa=3` piped through subprocess.

- **`deploy_raphael_tts_alpine.yml`** — targets Alpine-based worker nodes. Uses `apk` for native packages (`py3-onnxruntime`, `py3-numpy`, `espeak-ng`) to avoid C++ compilation. Also deploys a reference audio extractor script (`extract_ref.sh`) that pulls a YouTube clip via `yt-dlp`, applies highpass/lowpass filtering and loudness normalization via `ffmpeg`, and saves a clean 22050 Hz mono WAV reference.

### Voice Migration Playbook

`migrate-raphael-voice.yml` handles the full lifecycle:

1. **Export** — finds the latest PyTorch Lightning `.ckpt` on `thinkpad-p53`, exports it to `raphael.onnx` via `piper.train.export_onnx`, and fetches the ONNX + config to the control node.
2. **Deploy** — copies `raphael.onnx` and `raphael.onnx.json` to `agx-orin` at `/opt/raphael-multimodal/tts/voices`, restarts `raphael-tts`, and verifies health at `http://localhost:8880/health`.
3. **Retire** — stops and disables the legacy `raphael-tts` systemd service on `worker-01`.

### Nightly GPT-SoVITS Training

`nightly-tts-train.yml` configures autonomous voice optimization on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`
- Sets up a sudoers rule allowing `maynard` to start/stop/restart `gpt-sovits-backend` and `raphael-tts` without password
- Creates a `raphael-tts-nightly-train.service` (Type=oneshot) with CUDA library paths for the GPT-SoVITS venv
- Activates a daily timer at **03:00 AM** via `raphael-tts-nightly-train.timer`

## Deployment & Wiring

| Component | Playbook | Target | Service Name |
|---|---|---|---|
| Kokoro TTS | `deploy-orin-kokoro.yml` | `orin-nano` | `raphael-tts` |
| Piper TTS (Ubuntu) | `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | `raphael-tts` |
| Piper TTS (Alpine) | `deploy_raphael_tts_alpine.yml` | `worker-01` | `raphael-tts` |
| Voice migration | `migrate-raphael-voice.yml` | multi-host | — |
| Nightly training | `nightly-tts-train.yml` | `orin-nano` | `raphael-tts-nightly-train` |

**Port summary:**

| Port | Service | Protocol |
|---|---|---|
| `8001` | Faster-Whisper STT | HTTP |
| `8880` | Kokoro / Piper TTS | HTTP |

All services are managed via **systemd**. The `raphael-tts` service runs on port 8880 and exposes a `/health` endpoint for verification. The nightly training timer triggers at 03:00 daily, runs the optimizer script, and can restart the TTS service to pick up improved voice models.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **STT** | Speech-to-Text — converting spoken audio into written text |
| **TTS** | Text-to-Speech — converting written text into spoken audio |
| **ONNX** | Open Neural Network Exchange — an open format for representing ML models, enabling cross-platform inference |
| **DSP** | Digital Signal Processing — post-processing

---
*Curated by Raphael from Git + RAG on 2026-12-15 10:24 AM EST.*
