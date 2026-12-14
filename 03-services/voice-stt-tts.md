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
- **`DSP_PATH`** → `raphael_dsp.json` — custom post-processing config

The `get_engine()` function instantiates `Kokoro(MODEL_PATH, VOICES_PATH)` on first call. `get_dsp()` loads the JSON DSP config. The `apply_raphael_dsp(audio, sr)` function applies the configured signal processing chain to raw audio before returning bytes. The endpoint is exposed at `TTS_URL` (`http://orin-nano:8880/v1/audio/speech`).

### Faster-Whisper STT

Faster-Whisper runs on port `8001` on the Orin Nano, exposing an OpenAI-compatible `/v1/audio/transcriptions` endpoint. The URL is configured via `STT_URL` in `config.py`, defaulting to `http://orin-nano.home:8001/v1/audio/transcriptions`.

### Legacy Piper TTS

The original Piper deployment used `en_US-amy-medium` as the base voice. Two Ansible playbooks handled deployment:

- **`deploy_raphael_tts_ubuntu.yml`** — targets Ubuntu nodes (e.g., `thinkpad-p53`), installs `onnxruntime-gpu` in a venv at `/opt/piper/venv`, downloads the ONNX model to `/opt/piper/voices/`, and deploys a `server.py` HTTP server using `ThreadingHTTPServer` with CUDA execution provider.
- **`deploy_raphael_tts_alpine.yml`** — targets Alpine-based worker nodes, installs `py3-onnxruntime` and `espeak-ng` via `apk`, deploys to `/opt/raphael-tts/`.

Both playbooks include a reference audio extraction script (`extract_ref.sh`) that pulls a clip from YouTube via `yt-dlp`, applies highpass/lowpass filtering and loudness normalization via `ffmpeg`, and saves a clean reference WAV.

### Voice Fine-Tuning & Migration

The `migrate-raphael-voice.yml` playbook handles the full voice migration pipeline:

1. **Export** — finds the latest PyTorch Lightning `.ckpt` on `thinkpad-p53`, exports it to `raphael.onnx` via `piper.train.export_onnx`
2. **Deploy** — copies `raphael.onnx` + `raphael.onnx.json` to `agx-orin` at `/opt/raphael-multimodal/tts/voices/`, restarts `raphael-tts`
3. **Verify** — hits `http://localhost:8880/health` with retries
4. **Retire** — stops and disables legacy `raphael-tts` on `worker-01`

### GPT-SoVITS Nightly Training

The `nightly-tts-train.yml` playbook configures autonomous voice optimization on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`
- Creates a sudoers rule (`/etc/sudoers.d/raphael-tts-train`) allowing `maynard` passwordless control of `gpt-sovits-backend` and `raphael-tts` services only
- Installs `raphael-tts-nightly-train.service` as a `oneshot` systemd unit running under `maynard`
- Sets `LD_LIBRARY_PATH` to include CUDA 12.6, cuDSS, and cuSPARSELT libraries from the GPT-SoVITS venv
- Activates a daily timer at **03:00 AM** via `raphael-tts-nightly-train.timer`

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
| `raphael-tts` | service | `orin-nano`, `agx-orin` | manual/boot |
| `raphael-tts-nightly-train` | oneshot | `orin-nano` | timer 03:00 |
| `raphael-tts-nightly-train.timer` | timer | `orin-nano` | daily |
| `gpt-sovits-backend` | service | `orin-nano` | manual/boot |

### Ansible Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper setup |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Alpine Piper setup |
| `migrate-raphael-voice.yml` | multi-host | Export & deploy custom voice |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS nightly training |
| `deploy-orin-kokoro.yml` | `orin-nano

---
*Curated by Raphael from Git + RAG on 2026-12-14 08:08 AM EST.*
