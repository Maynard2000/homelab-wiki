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

Two lazy-init functions (`get_engine()` and `get_dsp()`) load the Kokoro ONNX session and DSP config on first request. The `apply_raphael_dsp()` function takes raw numpy audio and the sample rate, applies the DSP chain from the JSON config, and returns encoded audio bytes. The endpoint is exposed at `TTS_URL` (`http://orin-nano:8880/v1/audio/speech`).

### Faster-Whisper STT

Faster-Whisper runs on `orin-nano` port `8001`, exposing an OpenAI-compatible `/v1/audio/transcriptions` endpoint. The URL is configured via the `STT_URL` environment variable in `config.py`, defaulting to `http://orin-nano.home:8001/v1/audio/transcriptions`.

### Legacy Piper TTS (Historical)

The original Piper deployment used two Ansible playbooks:

- **`deploy_raphael_tts_ubuntu.yml`** — targeted `thinkpad-p53`, installed `onnxruntime-gpu` in a venv at `/opt/piper`, downloaded `en_US-amy-medium.onnx` + `.json` to `/opt/piper/voices/`, and deployed a `server.py` HTTP server using `ThreadingHTTPServer` with CUDA execution provider.
- **`deploy_raphael_tts_alpine.yml`** — targeted `worker-01`, installed native Alpine packages (`py3-onnxruntime`, `espeak-ng`, `ffmpeg`) and deployed a similar synthesis wrapper at `/opt/raphael-tts/scripts/raphael_speak.py`.

Both playbooks also deployed a reference audio extractor script (`extract_ref.sh`) that used `yt-dlp` and `ffmpeg` to pull and normalize a reference clip from YouTube for voice cloning experiments.

### Voice Migration Playbook

The `migrate-raphael-voice.yml` playbook orchestrated the full voice lifecycle:

1. **Export** — found the latest PyTorch Lightning `.ckpt` on `thinkpad-p53`, exported it to `raphael.onnx` via `piper.train.export_onnx`, and fetched the artifacts to `ai-master` staging.
2. **Deploy** — copied `raphael.onnx` + `.json` to `agx-orin` at `/opt/raphael-multimodal/tts/voices/`, restarted `raphael-tts`, and verified health at `http://localhost:8880/health`.
3. **Retire** — stopped and disabled legacy `raphael-tts` on `thinkpad-p53` and `worker-01`.

### GPT-SoVITS Nightly Training

The `nightly-tts-train.yml` playbook configures autonomous voice optimization on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`
- Creates a systemd oneshot service (`raphael-tts-nightly-train.service`) running under user `maynard` with CUDA library paths pointing to the GPT-SoVITS venv at `/opt/gpt-sovits/venv`
- Sets a **03:00 AM daily timer** (`raphael-tts-nightly-train.timer`)
- Grants passwordless `sudo` for `gpt-sovits-backend` and `raphael-tts` service control via `/etc/sudoers.d/raphael-tts-train`

## Deployment & Wiring

### Ports & Endpoints

| Endpoint | URL | Protocol |
|---|---|---|
| STT (Whisper) | `orin-nano:8001` | HTTP REST |
| TTS (Kokoro) | `orin-nano:8880` | HTTP REST |
| TTS Health | `localhost:8880/health` | HTTP GET |

### Systemd Services

| Service | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `orin-nano` | long-running | manual/boot |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | 03:00 timer |
| `gpt-sovits-backend` | `orin-nano` | long-running | manual/boot |

### Key Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-kokoro.yml` | `orin-nano` | Deploy Kokoro sidecar |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS nightly timer |
| `migrate-raphael-voice.yml` | multi-host | Export & deploy voice |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper (Ubuntu) |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Legacy Piper (Alpine) |

### Environment Variables (config.py)

- **`STT_URL`** — defaults to `http://orin-nano.home:8001/v1/audio/transcriptions`
- **`TTS_URL`** — defaults to `http://orin-nano.home

---
*Curated by Raphael from Git + RAG on 2026-12-14 03:48 AM EST.*
