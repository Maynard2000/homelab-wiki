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

On first request, `get_engine()` instantiates `Kokoro(MODEL_PATH, VOICES_PATH)` and `get_dsp()` loads the JSON config. The `apply_raphael_dsp()` function takes the raw numpy audio array and sample rate, applies the DSP chain, and returns encoded audio bytes. The service listens on port `8880` and exposes `/v1/audio/speech` (matching the `TTS_URL` in `config.py`).

### STT — Faster-Whisper

Faster-Whisper runs on `orin-nano` at port `8001`, exposing an OpenAI-compatible `/v1/audio/transcriptions` endpoint. The URL is configured via `STT_URL` in `config.py`, defaulting to `http://orin-nano.home:8001/v1/audio/transcriptions`.

### Legacy Piper TTS

The original Piper deployment used `en_US-amy-medium` as the base voice. Two Ansible playbooks handled deployment:

- **`deploy_raphael_tts_ubuntu.yml`** — targets Ubuntu nodes (e.g., ThinkPad P53). Installs `onnxruntime-gpu` in a venv at `/opt/piper`, downloads the ONNX model, and deploys a `server.py` that uses `CUDAExecutionProvider` for GPU-accelerated inference with `espeak-ng` for phoneme ID mapping.
- **`deploy_raphael_tts_alpine.yml`** — targets Alpine-based worker nodes. Uses `apk` packages (`py3-onnxruntime`, `py3-numpy`, `espeak-ng`) for zero-compilation deployment. Includes a reference audio extractor script (`extract_ref.sh`) that pulls a YouTube clip via `yt-dlp`, applies highpass/lowpass filtering and loudness normalization via `ffmpeg`, and saves a clean reference WAV.

### Voice Fine-Tuning & Migration

The **`migrate-raphael-voice.yml`** playbook handles the full voice migration pipeline:

1. **Export** — finds the latest PyTorch Lightning checkpoint on `thinkpad-p53`, exports it to `raphael.onnx` via `piper.train.export_onnx`, and copies the config alongside it.
2. **Deploy** — fetches the exported files to `ai-master` staging, then copies them to `agx-orin` at `/opt/raphael-multimodal/tts/voices/`. Restarts `raphael-tts` and verifies health at `http://localhost:8880/health`.
3. **Retire** — stops and disables legacy `raphael-tts` on `thinkpad-p53` and `worker-01`.

### Nightly GPT-SoVITS Training

The **`nightly-tts-train.yml`** playbook configures autonomous voice optimization on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`
- Creates a sudoers rule (`/etc/sudoers.d/raphael-tts-train`) allowing `maynard` passwordless control of `gpt-sovits-backend` and `raphael-tts` services only
- Installs a `oneshot` systemd service (`raphael-tts-nightly-train.service`) with CUDA library paths for the GPT-SoVITS venv
- Activates a daily timer at **03:00 AM** via `raphael-tts-nightly-train.timer`

## Deployment & Wiring

### Ports & Endpoints

| Endpoint | Port | Protocol |
|---|---|---|
| STT (Faster-Whisper) | `8001` | HTTP (OpenAI-compat) |
| TTS (Kokoro/Piper) | `8880` | HTTP (OpenAI-compat) |

### Key Paths

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/tts` | Kokoro TTS sidecar root |
| `/opt/piper` | Legacy Piper server + venv |
| `/opt/raphael-tts` | TTS scripts, models, refs |
| `/opt/raphael-tts-dataset/train_sage` | GPT-SoVITS training |
| `/opt/gpt-sovits/venv` | GPT-SoVITS Python venv |

### Systemd Services

| Unit | Type | Host | Trigger |
|---|---|---|---|
| `raphael-tts` | service | `orin-nano` | manual/boot |
| `raphael-tts-nightly-train` | oneshot | `orin-nano` | 03:00 timer |
| `gpt-sovits-backend` | service | `orin-nano` | manual/boot |

### Ansible Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_raphael_tts_ubuntu.yml` | Ubuntu workers | Piper TTS + venv |
| `deploy_raphael_tts_alpine.yml` | Alpine workers | Native ONNX TTS |
| `migrate-raphael-voice.yml` | P53 → AGX Orin | Voice export/deploy |
| `nightly-tts-tr

---
*Curated by Raphael from Git + RAG on 2026-12-19 05:19 AM EST.*
