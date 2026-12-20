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

The `get_engine()` function instantiates `Kokoro(MODEL_PATH, VOICES_PATH)` on first call. The `get_dsp()` function loads the JSON DSP config. The `apply_raphael_dsp(audio, sr)` function applies the configured DSP chain to raw audio before returning bytes. The endpoint is exposed at `TTS_URL` (`http://orin-nano:8880/v1/audio/speech`).

### STT Service

Faster-Whisper runs on `orin-nano` port `8001`, exposing an OpenAI-compatible `/v1/audio/transcriptions` endpoint. The URL is configured via `STT_URL` in `config.py`, defaulting to `http://orin-nano.home:8001/v1/audio/transcriptions`.

### Legacy Piper TTS

The original Piper-based TTS used `en_US-amy-medium` as the base voice. Deployment playbooks (`deploy_raphael_tts_ubuntu.yml`, `deploy_raphael_tts_alpine.yml`) set up the full pipeline:

- **Directory**: `/opt/raphael-tts` (models, refs, output, scripts) and `/opt/piper` (venv, voices, server).
- **Dependencies**: `onnxruntime-gpu`, `numpy`, `espeak-ng`, `ffmpeg`, `yt-dlp`.
- **Server**: A `ThreadingHTTPServer` at `/opt/piper/server.py` that loads the ONNX model with `CUDAExecutionProvider`, uses `espeak-ng` for phoneme ID mapping, and synthesizes audio via ONNX Runtime inference.

The Alpine variant (`deploy_raphael_tts_alpine.yml`) uses `apk` packages (`py3-onnxruntime`, `py3-numpy`) for zero C++ compilation, targeting resource-constrained worker nodes.

### Voice Fine-Tuning & Export

The `migrate-raphael-voice.yml` playbook handles the full voice migration pipeline:

1. **Export on ThinkPad P53**: Finds the latest PyTorch Lightning checkpoint (`.ckpt`), exports it to `raphael.onnx` via `piper.train.export_onnx`, and copies the config alongside.
2. **Deploy to AGX Orin**: Copies `raphael.onnx` and `raphael.onnx.json` to `/opt/raphael-multimodal/tts/voices/`, restarts `raphael-tts`, and verifies health at `http://localhost:8880/health`.
3. **Retire legacy**: Stops and disables `raphael-tts` on `thinkpad-p53` and `worker-01`.

### Nightly GPT-SoVITS Training

The `nightly-tts-train.yml` playbook configures autonomous nightly voice optimization on `orin-nano`:

- **Script**: `autonomous_voice_optimizer.py` deployed to `/opt/raphael-tts-dataset/train_sage/`.
- **Virtualenv**: `/opt/gpt-sovits/venv` with CUDA library paths configured via `LD_LIBRARY_PATH`.
- **Systemd service**: `raphael-tts-nightly-train.service` (type `oneshot`, user `maynard`), triggered daily at **03:00 AM** via `raphael-tts-nightly-train.timer`.
- **Sudoers**: Passwordless `systemctl` control granted for `gpt-sovits-backend` and `raphael-tts` services only.

## Deployment & Wiring

### Port Summary

| Service | Port | Protocol | Host |
|---|---|---|---|
| Faster-Whisper STT | `8001` | HTTP | `orin-nano` |
| Kokoro TTS | `8880` | HTTP | `orin-nano` |
| Legacy Piper TTS | `8880` | HTTP | `agx-orin` |

### Systemd Units

| Unit | Type | Host | Trigger |
|---|---|---|---|
| `raphael-tts` | service | `orin-nano` | on-demand |
| `raphael-tts-nightly-train` | oneshot | `orin-nano` | 03:00 timer |
| `gpt-sovits-backend` | service | `orin-nano` | on-demand |

### Key Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-kokoro.yml` | `orin-nano` | Deploy Kokoro-82M sidecar |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper TTS (Ubuntu) |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Legacy Piper TTS (Alpine) |
| `migrate-raphael-voice.yml` | multi-host | Export & deploy fine-tuned voice |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS nightly training |

### Environment Variables

From `config.py`:

- `STT_URL`: Defaults to `http://orin-nano.home:8001/v1/audio/transcriptions`
- `TTS_URL`: Defaults to `

---
*Curated by Raphael from Git + RAG on 2026-12-20 06:36 AM EST.*
