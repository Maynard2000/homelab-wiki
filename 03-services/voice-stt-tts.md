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

- **`MODEL_PATH`** → `kokoro-v1.0.onnx` — the quantized Kokoro-82M model.
- **`VOICES_PATH`** → `voices-v1.0.bin` — pre-built voice embeddings.
- **`DSP_PATH`** → `raphael_dsp.json` — custom post-processing config (EQ, normalization, etc.).

The `get_engine()` function instantiates `Kokoro(MODEL_PATH, VOICES_PATH)` on first call. The `get_dsp()` function loads the JSON DSP config. The `apply_raphael_dsp()` function takes raw numpy audio and applies the configured DSP chain before returning bytes. This lazy-load pattern keeps startup fast and memory usage minimal until the first synthesis request arrives.

The service is reachable at `TTS_URL` (`http://orin-nano:8880/v1/audio/speech`), following the OpenAI-compatible speech endpoint convention.

### STT — Faster-Whisper

Faster-Whisper runs on `orin-nano` port `8001`, exposing `/v1/audio/transcriptions`. The URL is configured via the `STT_URL` environment variable in `config.py`, defaulting to `http://orin-nano.home:8001/v1/audio/transcriptions`. It accepts audio input and returns transcribed text, enabling Raphael to process voice commands and queries.

### Legacy Piper TTS (Historical)

Two Ansible playbooks deployed Piper TTS across the fleet:

- **`deploy_raphael_tts_ubuntu.yml`** — targets Ubuntu nodes (default: `thinkpad-p53`). Installs `onnxruntime-gpu` in a venv at `/opt/piper`, downloads the `en_US-amy-medium` voice model, and deploys a `server.py` HTTP server using `ThreadingHTTPServer` with CUDA execution provider.
- **`deploy_raphael_tts_alpine.yml`** — targets Alpine-based worker nodes (default: `worker-01`). Uses `apk` packages (`py3-onnxruntime`, `py3-numpy`, `espeak-ng`) for zero-compilation deployment to `/opt/raphael-tts`.

Both playbooks also deploy a reference audio extraction script (`extract_ref.sh`) that pulls a specific YouTube clip via `yt-dlp`, applies highpass/lowpass filtering and loudness normalization via `ffmpeg`, and saves a clean reference WAV for voice cloning experiments.

### Voice Migration & Fine-Tuning

The **`migrate-raphael-voice.yml`** playbook handles the full voice lifecycle:

1. **Export** — finds the latest PyTorch Lightning checkpoint on `thinkpad-p53`, exports it to `raphael.onnx` via `piper.train.export_onnx`.
2. **Deploy** — copies the ONNX model + config to `agx-orin` at `/opt/raphael-multimodal/tts/voices/`, restarts `raphael-tts`, and verifies health at `http://localhost:8880/health`.
3. **Retire** — stops and disables legacy `raphael-tts` services on `thinkpad-p53` and `worker-01`.

### Nightly GPT-SoVITS Training

The **`nightly-tts-train.yml`** playbook configures autonomous voice optimization on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`.
- Creates a sudoers rule (`/etc/sudoers.d/raphael-tts-train`) allowing `maynard` to start/stop/restart `gpt-sovits-backend` and `raphael-tts` without password.
- Installs a `oneshot` systemd service (`raphael-tts-nightly-train.service`) with CUDA library paths configured via `LD_LIBRARY_PATH`.
- Activates a daily timer at **03:00 AM** via `raphael-tts-nightly-train.timer`.

## Deployment & Wiring

### Ports & Endpoints

| Service | Port | Endpoint | Host |
|---|---|---|---|
| Faster-Whisper STT | `8001` | `/v1/audio/transcriptions` | `orin-nano` |
| Kokoro TTS | `8880` | `/v1/audio/speech` | `orin-nano` |
| Piper TTS (legacy) | `8880` | `/health` | `agx-orin` |

### Systemd Services

| Unit | Type | Host | Trigger |
|---|---|---|---|
| `raphael-tts` | service | `agx-orin` | manual/restart |
| `raphael-tts-nightly-train` | oneshot | `orin-nano` | timer 03:00 |
| `raphael-tts-nightly-train.timer` | timer | `orin-nano` | daily |
| `gpt-sovits-backend` | service | `orin-nano` | managed by optimizer |

### Key Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Piper TTS server + venv |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Alpine native Piper TTS |
| `migrate-raphael-voice.yml` | multi-host | Export, deploy, retire voice |
| `nightly-tts-train.yml` | `orin-n

---
*Curated by Raphael from Git + RAG on 2026-12-14 02:21 AM EST.*
