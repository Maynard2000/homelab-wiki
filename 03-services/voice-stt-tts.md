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
- **`DSP_PATH`** → `raphael_dsp.json` — custom post-processing config (EQ, compression, gain)

The `get_engine()` and `get_dsp()` functions use a singleton pattern: the model and DSP config are loaded once on first request, then cached in module-level globals (`_kokoro`, `_dsp`). The `apply_raphael_dsp()` function takes raw audio from Kokoro and applies the DSP chain before returning encoded bytes.

The endpoint is exposed at `TTS_URL` (`http://orin-nano:8880/v1/audio/speech`), compatible with the OpenAI TTS API shape.

### Faster-Whisper STT

Faster-Whisper runs on `orin-nano` at port `8001`, exposing `/v1/audio/transcriptions`. It accepts audio files and returns transcribed text. The URL is configured via the `STT_URL` environment variable in `config.py`, defaulting to `http://orin-nano.home:8001/v1/audio/transcriptions`.

### Legacy Piper TTS

The original TTS stack used **Piper** with the `en_US-amy-medium` voice model. Deployment playbooks exist for both Ubuntu (`deploy_raphael_tts_ubuntu.yml`) and Alpine (`deploy_raphael_tts_alpine.yml`):

- **Ubuntu (ThinkPad P53):** Installed `onnxruntime-gpu` in a venv at `/opt/piper`, downloaded the ONNX model, and ran a `ThreadingHTTPServer` with CUDA execution provider.
- **Alpine (worker-01):** Used native `py3-onnxruntime` packages with `espeak-ng` for phonemization, deployed to `/opt/raphael-tts`.

Both deployed a `raphael_speak.py` synthesis wrapper and an `extract_ref.sh` script that pulled reference audio from YouTube via `yt-dlp` and `ffmpeg` for voice cloning experiments.

### Fine-Tuned Voice Migration

The `migrate-raphael-voice.yml` playbook handled the full voice migration pipeline:

1. **Export** — Found the latest PyTorch Lightning checkpoint on `thinkpad-p53`, exported it to `raphael.onnx` via `piper.train.export_onnx`
2. **Deploy** — Copied the ONNX model to `agx-orin` at `/opt/raphael-multimodal/tts/voices/`, restarted `raphael-tts`, and verified health at `localhost:8880/health`
3. **Retire** — Stopped and disabled legacy `raphael-tts` services on `thinkpad-p53` and `worker-01`

### GPT-SoVITS Nightly Training

The `nightly-tts-train.yml` playbook configures autonomous voice optimization on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`
- Creates a sudoers rule allowing `maynard` to control only `gpt-sovits-backend` and `raphael-tts` services without password
- Installs a `oneshot` systemd service (`raphael-tts-nightly-train.service`) with CUDA library paths for the GPT-SoVITS venv
- Activates a daily timer at **03:00 AM** via `raphael-tts-nightly-train.timer`

## Deployment & Wiring

### Ports & Endpoints

| Service | Port | Endpoint | Host |
|---|---|---|---|
| Faster-Whisper STT | `8001` | `/v1/audio/transcriptions` | `orin-nano` |
| Kokoro TTS | `8880` | `/v1/audio/speech` | `orin-nano` |
| TTS Health Check | `8880` | `/health` | `orin-nano` |

### Environment Variables (config.py)

| Variable | Default |
|---|---|
| `STT_URL` | `http://orin-nano.home:8001/v1/audio/transcriptions` |
| `TTS_URL` | `http://orin-nano.home:8880/v1/audio/speech` |

### Systemd Services

| Unit | Type | Host | Trigger |
|---|---|---|---|
| `raphael-tts` | long-running | `orin-nano` | boot |
| `raphael-tts-nightly-train` | oneshot | `orin-nano` | 03:00 timer |
| `gpt-sovits-backend` | long-running | `orin-nano` | boot |

### Key Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-kokoro.yml` | `orin-nano` | Deploy Kokoro-82M sidecar |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper TTS (Ubuntu) |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Legacy Piper TTS (Alpine) |
| `migrate-raphael-voice.yml` | multi-host | Export & deploy fine-tuned voice |
| `nightly-tts-train.yml` |

---
*Curated by Raphael from Git + RAG on 2026-12-15 07:50 PM EST.*
