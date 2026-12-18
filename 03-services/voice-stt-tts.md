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

- **`MODEL_PATH`** — `kokoro-v1.0.onnx` (the quantized Kokoro-82M model)
- **`VOICES_PATH`** — `voices-v1.0.bin` (voice embedding binary)
- **`DSP_PATH`** — `raphael_dsp.json` (custom post-processing config)

The `get_engine()` function instantiates `Kokoro(MODEL_PATH, VOICES_PATH)` on first call. The `get_dsp()` function loads the JSON DSP config. The `apply_raphael_dsp(audio, sr)` function applies the configured DSP chain to raw audio before returning bytes. This lazy pattern keeps cold-start fast and avoids holding GPU memory until the first synthesis request.

### STT Endpoint

Faster-Whisper runs on port `8001` and exposes an OpenAI-compatible `/v1/audio/transcriptions` endpoint. The `config.py` variable `STT_URL` resolves to `http://orin-nano.home:8001/v1/audio/transcriptions` by default.

### TTS URL Wiring

`config.py` sets `TTS_URL` to `http://orin-nano.home:8880/v1/audio/speech`, pointing at the Kokoro sidecar. Any service that needs Raphael to speak calls this URL with text input and receives audio output.

### Legacy Piper Deployment

Two Ansible playbooks handle the original Piper setup:

- **`deploy_raphael_tts_ubuntu.yml`** — targets Ubuntu nodes (default: `thinkpad-p53`). Installs `onnxruntime-gpu`, `espeak-ng`, `ffmpeg`, downloads the `en_US-amy-medium` ONNX model, and deploys a `ThreadingHTTPServer`-based TTS server at `/opt/piper/server.py` using CUDA execution provider.
- **`deploy_raphael_tts_alpine.yml`** — targets Alpine-based worker nodes (default: `worker-01`). Uses `apk` packages (`py3-onnxruntime`, `py3-numpy`, `espeak-ng`) for zero-compilation deployment. Includes a reference audio extractor script (`extract_ref.sh`) that pulls a YouTube clip, applies highpass/lowpass filtering and loudness normalization via `ffmpeg`, and saves a clean reference WAV.

### Voice Migration Playbook

`migrate-raphael-voice.yml` orchestrates the full voice lifecycle:

1. **Export** — finds the latest PyTorch Lightning `.ckpt` on `thinkpad-p53`, exports it to `raphael.onnx` via `piper.train.export_onnx`, copies the config JSON alongside it.
2. **Deploy** — copies `raphael.onnx` + `raphael.onnx.json` to `agx-orin` at `/opt/raphael-multimodal/tts/voices/`, restarts the `raphael-tts` systemd service, and verifies health at `http://localhost:8880/health`.
3. **Retire** — stops and disables legacy `raphael-tts` on `thinkpad-p53` and `worker-01`.

### Nightly GPT-SoVITS Training

`nightly-tts-train.yml` configures autonomous voice optimization on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`
- Creates a sudoers rule (`/etc/sudoers.d/raphael-tts-train`) granting `maynard` passwordless control over `gpt-sovits-backend` and `raphael-tts` services only
- Installs a `oneshot` systemd service (`raphael-tts-nightly-train.service`) with CUDA library paths configured via `LD_LIBRARY_PATH`
- Activates a daily timer at **03:00 AM** via `raphael-tts-nightly-train.timer`

## Deployment & Wiring

### Ports

| Port | Service | Protocol |
|---|---|---|
| `8001` | Faster-Whisper STT | HTTP |
| `8880` | Kokoro TTS / Piper TTS | HTTP |

### Systemd Services

| Unit | Host | Type |
|---|---|---|
| `raphael-tts` | `orin-nano`, `agx-orin` | long-running |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot (timer) |
| `gpt-sovits-backend` | `orin-nano` | long-running |

### Key Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-kokoro.yml` | `orin-nano` | Deploy Kokoro sidecar |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper on Ubuntu |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Legacy Piper on Alpine |
| `migrate-raphael-voice.yml` | multi-host | Export & deploy fine-tuned voice |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS nightly training |

### Environment Variables

All voice endpoints are configurable via `.env` or environment overrides in `config.py`:

- `STT_URL` — defaults to `http://orin-nano.home:8001/v1/audio/transcriptions`
- `TTS_URL` — defaults to `http://orin-nano.home:8880/v1/audio/speech`
-

---
*Curated by Raphael from Git + RAG on 2026-12-18 10:08 AM EST.*
