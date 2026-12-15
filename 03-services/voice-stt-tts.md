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
- **`DSP_PATH`** → `raphael_dsp.json` — custom post-processing (EQ, normalization, etc.).

The `get_engine()` and `get_dsp()` functions use a singleton pattern: the ONNX model and DSP config are loaded once on first request, then cached in module-level globals (`_kokoro`, `_dsp`). The `apply_raphael_dsp()` function takes raw NumPy audio arrays and the sample rate, applies the DSP chain, and returns encoded audio bytes.

The service is reachable at `TTS_URL` (`http://orin-nano:8880/v1/audio/speech`), following the OpenAI TTS API convention.

### Faster-Whisper STT

Faster-Whisper runs on port `8001` on the Orin Nano, exposing `/v1/audio/transcriptions`. The URL is configured via the `STT_URL` environment variable in `config.py`, defaulting to `http://orin-nano.home:8001/v1/audio/transcriptions`.

### Legacy Piper TTS (Historical)

The original Piper deployment used `en_US-amy-medium` as the base voice. Two Ansible playbooks handled deployment:

- **`deploy_raphael_tts_ubuntu.yml`** — targeted the ThinkPad P53. Installed `onnxruntime-gpu` in a venv at `/opt/piper`, downloaded the ONNX model, and deployed a `server.py` HTTP server using `ThreadingHTTPServer` with CUDA execution provider.
- **`deploy_raphael_tts_alpine.yml`** — targeted Alpine-based worker nodes. Used `py3-onnxruntime` via `apk` (zero C++ compilation), deployed to `/opt/raphael-tts`.

Both playbooks also deployed an `extract_ref.sh` script that used `yt-dlp` and `ffmpeg` to pull a reference audio clip from YouTube, apply bandpass filtering and loudness normalization, and save it for voice cloning.

### Voice Fine-Tuning & Migration

The **`migrate-raphael-voice.yml`** playbook handled the full voice migration pipeline:

1. **Export** — found the latest PyTorch Lightning `.ckpt` checkpoint on the ThinkPad P53, exported it to `raphael.onnx` via `piper.train.export_onnx`.
2. **Deploy** — copied `raphael.onnx` + `raphael.onnx.json` to `agx-orin` at `/opt/raphael-multimodal/tts/voices`, restarted `raphael-tts`, and verified health at `http://localhost:8880/health`.
3. **Retire** — stopped and disabled legacy `raphael-tts` services on `thinkpad-p53` and `worker-01`.

### GPT-SoVITS Nightly Training

The **`nightly-tts-train.yml`** playbook configures autonomous voice optimization on the Orin Nano:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage`.
- Creates a sudoers rule (`/etc/sudoers.d/raphael-tts-train`) allowing `maynard` to start/stop/restart `gpt-sovits-backend` and `raphael-tts` without a password.
- Installs a **systemd oneshot service** (`raphael-tts-nightly-train.service`) with `LD_LIBRARY_PATH` pointing to CUDA 12.6 libraries for aarch64.
- Activates a **daily timer** at 03:00 AM via `raphael-tts-nightly-train.timer`.

## Deployment & Wiring

### Ports & Endpoints

| Endpoint | URL | Protocol |
|---|---|---|
| STT | `orin-nano:8001` | OpenAI-compatible |
| TTS | `orin-nano:8880` | OpenAI-compatible |
| TTS Health | `localhost:8880/health` | HTTP GET |

### Systemd Units

| Unit | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `orin-nano` | service | manual/boot |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | 03:00 timer |
| `gpt-sovits-backend` | `orin-nano` | service | manual/boot |

### Key Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-kokoro.yml` | `orin-nano` | Deploy Kokoro sidecar |
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` | Migrate services to Orin Nano |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS nightly training |
| `migrate-raphael-voice.yml` | multi-host | Export & deploy fine-tuned voice |

### Environment Variables (from `config.py`)

```
STT_URL=http://orin-nano.home:8001/v1/audio/transcriptions
TTS_URL=http://orin-nano.home:8880/v1/audio/speech
```

Both are overridable via `.env`. The `

---
*Curated by Raphael from Git + RAG on 2026-12-15 09:33 AM EST.*
