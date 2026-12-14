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
- **`DSP_PATH`** → `raphael_dsp.json` — custom post-processing (EQ, normalization, etc.)

The `get_engine()` and `get_dsp()` functions use a singleton pattern: the model and DSP config are loaded once on first request, then cached in module-level globals (`_kokoro`, `_dsp`). The `apply_raphael_dsp()` function takes raw audio from Kokoro and applies the Raphael-specific DSP chain before returning bytes.

The service is wired into `config.py` via:

```
TTS_URL = os.getenv("TTS_URL", f"http://{ORIN_NANO_HOST}:8880/v1/audio/speech")
```

### Faster-Whisper STT

Faster-Whisper runs on `orin-nano` at port `8001`, exposing an OpenAI-compatible `/v1/audio/transcriptions` endpoint. The URL is configured in `config.py`:

```
STT_URL = os.getenv("STT_URL", f"http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions")
```

### Legacy Piper TTS (Historical)

Two Ansible playbooks deployed Piper on earlier hardware:

- **`deploy_raphael_tts_ubuntu.yml`** — targets `thinkpad-p53`, installs `onnxruntime-gpu` in a venv at `/opt/piper`, downloads `en_US-amy-medium.onnx`, and deploys a `server.py` HTTP server using `ThreadingHTTPServer` with CUDA execution provider.
- **`deploy_raphael_tts_alpine.yml`** — targets `worker-01`, uses native Alpine packages (`py3-onnxruntime`, `py3-numpy`, `espeak-ng`) for zero-compilation deployment at `/opt/raphael-tts`.

Both playbooks also deploy a reference audio extractor script (`extract_ref.sh`) that pulls a clip from YouTube via `yt-dlp`, applies highpass/lowpass filtering and loudness normalization via `ffmpeg`, and saves a clean reference WAV for voice cloning.

### Voice Migration Pipeline

The `migrate-raphael-voice.yml` playbook handles the full lifecycle:

1. **Export** — finds the latest PyTorch Lightning `.ckpt` on `thinkpad-p53`, exports it to `raphael.onnx` via `piper.train.export_onnx`
2. **Deploy** — copies `raphael.onnx` + `raphael.onnx.json` to `agx-orin` at `/opt/raphael-multimodal/tts/voices/`, restarts `raphael-tts`, and verifies health at `http://localhost:8880/health`
3. **Retire** — stops and disables legacy `raphael-tts` on `thinkpad-p53` and `worker-01`

### GPT-SoVITS Nightly Training

The `nightly-tts-train.yml` playbook configures autonomous voice optimization on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`
- Uses a venv at `/opt/gpt-sovits/venv` with CUDA library paths for `cudss`, `cusparselt`, and CUDA 12.6
- Creates a sudoers rule allowing `maynard` to control only `gpt-sovits-backend` and `raphael-tts` services without password
- Installs `raphael-tts-nightly-train.service` as a `oneshot` systemd unit with a daily **03:00 AM** timer

## Deployment & Wiring

### Ports & Endpoints

| Service | Port | Endpoint | Host |
|---|---|---|---|
| Faster-Whisper STT | `8001` | `/v1/audio/transcriptions` | `orin-nano` |
| Kokoro TTS | `8880` | `/v1/audio/speech` | `orin-nano` |
| Kokoro Health | `8880` | `/health` | `orin-nano` |

### Systemd Units

| Unit | Type | Host | Trigger |
|---|---|---|---|
| `raphael-tts` | service | `orin-nano` | manual/boot |
| `raphael-tts-nightly-train` | oneshot | `orin-nano` | 03:00 timer |
| `gpt-sovits-backend` | service | `orin-nano` | manual/boot |

### Key Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-kokoro.yml` | `orin-nano` | Deploy Kokoro-82M sidecar |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper TTS (Ubuntu) |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Legacy Piper TTS (Alpine) |
| `migrate-raphael-voice.yml` | multi-host | Export & deploy fine-tuned voice |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS nightly training |

### Environment Variables

All voice service URLs are configurable via `.env` and resolved in `config

---
*Curated by Raphael from Git + RAG on 2026-12-14 05:15 AM EST.*
