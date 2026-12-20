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

- **Model**: `kokoro-v1.0.onnx` — the quantized Kokoro-82M ONNX graph.
- **Voices**: `voices-v1.0.bin` — pre-trained voice embeddings.
- **DSP**: `raphael_dsp.json` — custom post-processing config (EQ, normalization, etc.) applied via `apply_raphael_dsp()`.

The `get_engine()` and `get_dsp()` functions use a global-cached pattern: the model and DSP config are loaded once on first request and reused thereafter. The endpoint is exposed at `TTS_URL` (`http://orin-nano:8880/v1/audio/speech`).

### Faster-Whisper STT

Faster-Whisper runs on `orin-nano` port `8001`, exposing an OpenAI-compatible `/v1/audio/transcriptions` endpoint. The URL is configured via `STT_URL` in `config.py`, defaulting to `http://orin-nano.home:8001/v1/audio/transcriptions`.

### Legacy Piper TTS

The original Piper-based TTS used `en_US-amy-medium` as its base voice model. Deployment playbooks (`deploy_raphael_tts_ubuntu.yml`, `deploy_raphael_tts_alpine.yml`) set up the full pipeline:

- **Directory**: `/opt/raphael-tts` (models, refs, output, scripts) and `/opt/piper` (venv, voices, server).
- **Dependencies**: `onnxruntime-gpu`, `numpy`, `espeak-ng`, `ffmpeg`, `yt-dlp`.
- **Server**: A `ThreadingHTTPServer`-based Python HTTP server at `/opt/piper/server.py` that loads the ONNX model with `CUDAExecutionProvider` and synthesizes speech via espeak-ng phoneme mapping.

The Alpine variant (`deploy_raphael_tts_alpine.yml`) uses `apk` packages (`py3-onnxruntime`, `py3-numpy`) for zero-compilation deployment on Alpine-based worker nodes.

### Voice Fine-Tuning & Export

The `migrate-raphael-voice.yml` playbook handles the full voice migration pipeline:

1. **Find** the latest PyTorch Lightning checkpoint on `thinkpad-p53`.
2. **Export** it to `raphael.onnx` via `piper.train.export_onnx`.
3. **Fetch** the ONNX artifacts to `ai-master` staging (`/tmp/raphael-voice/`).
4. **Deploy** to `agx-orin` at `/opt/raphael-multimodal/tts/voices/`.
5. **Restart** `raphael-tts` and verify health at `http://localhost:8880/health`.
6. **Retire** legacy services on `thinkpad-p53` and `worker-01`.

### GPT-SoVITS Nightly Training

The `nightly-tts-train.yml` playbook configures autonomous voice optimization on `orin-nano`:

- **Script**: `autonomous_voice_optimizer.py` deployed to `/opt/raphael-tts-dataset/train_sage/`.
- **Systemd service**: `raphael-tts-nightly-train.service` (type `oneshot`), triggered daily at **03:00 AM** via `raphael-tts-nightly-train.timer`.
- **Environment**: Sets `LD_LIBRARY_PATH` for CUDA 12.6 libraries on aarch64.
- **Sudoers**: Grants `maynard` passwordless `systemctl` control for `gpt-sovits-backend` and `raphael-tts` services only.

## Deployment & Wiring

### Port Map

| Service | Port | Protocol | Host |
|---|---|---|---|
| Faster-Whisper STT | `8001` | HTTP | `orin-nano` |
| Kokoro TTS | `8880` | HTTP | `orin-nano` |
| Piper TTS (legacy) | `8880` | HTTP | `agx-orin` |

### Systemd Units

| Unit | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `agx-orin` | service | manual/restart |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | 03:00 timer |
| `gpt-sovits-backend` | `orin-nano` | service | manual |

### Key Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-kokoro.yml` | `orin-nano` | Deploy Kokoro-82M sidecar |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper TTS (Ubuntu) |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Legacy Piper TTS (Alpine) |
| `migrate-raphael-voice.yml` | multi-host | Export & deploy fine-tuned voice |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS nightly training |
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` | Tier-0 service migration |

### Config.py References

```python
STT_URL = os.getenv("STT_URL", f"http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions")
TTS_URL

---
*Curated by Raphael from Git + RAG on 2026-12-20 02:03 AM EST.*
