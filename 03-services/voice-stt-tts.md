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

- **Model path:** `kokoro-v1.0.onnx` — the quantized Kokoro-82M ONNX model.
- **Voices path:** `voices-v1.0.bin` — pre-built voice embeddings.
- **DSP config:** `raphael_dsp.json` — custom post-processing parameters (EQ, normalization, etc.).

The `get_engine()` and `get_dsp()` functions use a singleton pattern: the model and DSP config are loaded once on first request and cached in module-level globals (`_kokoro`, `_dsp`). The `apply_raphael_dsp()` function takes raw audio numpy arrays and the sample rate, applies the DSP chain, and returns encoded audio bytes.

The TTS endpoint is exposed at `TTS_URL` (`http://orin-nano:8880/v1/audio/speech`), following the OpenAI TTS API convention.

### STT — Faster-Whisper

Faster-Whisper runs on `orin-nano` port `8001`, exposing an OpenAI-compatible `/v1/audio/transcriptions` endpoint. The URL is configured via the `STT_URL` environment variable in `config.py`, defaulting to `http://orin-nano.home:8001/v1/audio/transcriptions`.

### Legacy Piper TTS

The original Piper deployment used `en_US-amy-medium` as the base voice model. Two Ansible playbooks handled deployment:

- **`deploy_raphael_tts_ubuntu.yml`** — targets Ubuntu nodes (e.g., ThinkPad P53). Installs `onnxruntime-gpu` in a venv at `/opt/piper`, downloads the ONNX model and config, and deploys a `server.py` that runs an ONNX inference session with `CUDAExecutionProvider` fallback to `CPUExecutionProvider`. Phonemization uses `espeak-ng` with IPA output.

- **`deploy_raphael_tts_alpine.yml`** — targets Alpine-based worker nodes. Uses `apk` packages (`py3-onnxruntime`, `py3-numpy`, `espeak-ng`) for zero-compilation deployment. Also deploys a reference audio extraction script (`extract_ref.sh`) that pulls a YouTube clip via `yt-dlp`, applies highpass/lowpass filtering and loudness normalization via `ffmpeg`, and saves a clean reference WAV.

### Voice Fine-Tuning & Migration

The **`migrate-raphael-voice.yml`** playbook handles the full voice migration pipeline:

1. **Export on ThinkPad P53:** Finds the latest PyTorch Lightning `.ckpt` checkpoint, exports it to `raphael.onnx` via `piper.train.export_onnx`, and copies the config alongside it.
2. **Deploy to AGX Orin:** Copies `raphael.onnx` and `raphael.onnx.json` to `/opt/raphael-multimodal/tts/voices/`, restarts the `raphael-tts` systemd service, and verifies health at `http://localhost:8880/health`.
3. **Retire legacy services:** Stops and disables `raphael-tts` on both ThinkPad P53 and `worker-01`.

### GPT-SoVITS Nightly Training

The **`nightly-tts-train.yml`** playbook configures autonomous voice optimization on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`.
- Creates a systemd oneshot service (`raphael-tts-nightly-train.service`) running under user `maynard` with CUDA library paths configured via `LD_LIBRARY_PATH`.
- A companion timer triggers the service daily at **03:00 AM**.
- A sudoers rule (`/etc/sudoers.d/raphael-tts-train`) grants `maynard` passwordless `systemctl` control over `gpt-sovits-backend` and `raphael-tts` services only.

## Deployment & Wiring

### Ports & Endpoints

| Endpoint | Port | Protocol |
|---|---|---|
| STT (Faster-Whisper) | `8001` | HTTP |
| TTS (Kokoro / Piper) | `8880` | HTTP |

### Systemd Services

| Service | Host | Type |
|---|---|---|
| `raphael-tts` | `orin-nano`, `agx-orin` | long-running |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot (timer) |
| `gpt-sovits-backend` | `orin-nano` | long-running |

### Key Playbooks

| Playbook | Purpose |
|---|---|
| `deploy_raphael_tts_ubuntu.yml` | Initial Piper TTS on Ubuntu |
| `deploy_raphael_tts_alpine.yml` | Initial Piper TTS on Alpine |
| `migrate-raphael-voice.yml` | Export fine-tuned voice, deploy to AGX Orin |
| `nightly-tts-train.yml` | GPT-SoVITS nightly training on Orin Nano |
| `deploy-orin-kokoro.yml` | Deploy Kokoro-82M sidecar to Orin Nano |

### Environment Variables

All voice endpoints are configured in `config.py` via environment variables with sensible defaults:

- `STT_URL` → `http://orin-nano.home:8001/v1/audio/transcriptions`
- `TTS_URL` → `http://orin-nano.home:8880/v1/audio/speech`

---
*Curated by Raphael from Git + RAG on 2026-12-14 01:39 AM EST.*
