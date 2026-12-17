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
- **`DSP_PATH`** → `raphael_dsp.json` — custom post-processing config (EQ, compression, normalization)

The `get_engine()` and `get_dsp()` functions use a singleton pattern (`global _kokoro, _dsp`) so the model loads once and stays resident. The `apply_raphael_dsp()` function takes raw NumPy audio arrays and the sample rate, applies the DSP chain, and returns encoded audio bytes.

### STT Endpoint

Configured via `config.py`:

```
STT_URL = http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions
TTS_URL = http://{ORIN_NANO_HOST}:8880/v1/audio/speech
```

Both resolve through environment variables with `orin-nano.home` as the default host.

### Legacy Piper TTS (Historical)

Two Ansible playbooks deployed Piper to different OS families:

- **`deploy_raphael_tts_ubuntu.yml`** — targets `thinkpad-p53`, installs `onnxruntime-gpu` in a venv at `/opt/piper`, downloads `en_US-amy-medium.onnx`, and deploys a `ThreadingHTTPServer`-based Python server using CUDA execution provider.
- **`deploy_raphael_tts_alpine.yml`** — targets `worker-01`, uses `apk` packages (`py3-onnxruntime`, `espeak-ng`) for a zero-compilation Alpine deployment at `/opt/raphael-tts`.

Both playbooks also deploy a reference audio extraction script (`extract_ref.sh`) that pulls a clip from YouTube via `yt-dlp`, applies highpass/lowpass filtering and loudness normalization with `ffmpeg`, and saves a clean `raphael_ref_predator.wav` for voice cloning reference.

### Voice Fine-Tuning & Export

The `migrate-raphael-voice.yml` playbook orchestrates the full voice migration:

1. **Export** — finds the latest PyTorch Lightning `.ckpt` on `thinkpad-p53`, exports it to `raphael.onnx` via `piper.train.export_onnx`
2. **Deploy** — copies `raphael.onnx` + `raphael.onnx.json` to `agx-orin` at `/opt/raphael-multimodal/tts/voices/`, restarts `raphael-tts`, and verifies health at `http://localhost:8880/health`
3. **Retire** — stops and disables legacy `raphael-tts` on `thinkpad-p53` and `worker-01`

### GPT-SoVITS Nightly Training

The `nightly-tts-train.yml` playbook configures autonomous voice optimization on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`
- Creates a sudoers rule (`/etc/sudoers.d/raphael-tts-train`) allowing `maynard` to start/stop/restart `gpt-sovits-backend` and `raphael-tts` without password
- Installs a **systemd oneshot service** (`raphael-tts-nightly-train.service`) with `LD_LIBRARY_PATH` pointing to CUDA 12.6 and GPT-SoVITS venv libraries
- Activates a **daily timer** at 03:00 AM (`raphael-tts-nightly-train.timer`)

## Deployment & Wiring

### Ports & Endpoints

| Service | Port | Endpoint |
|---|---|---|
| Faster-Whisper STT | `8001` | `/v1/audio/transcriptions` |
| Kokoro TTS | `8880` | `/v1/audio/speech` |
| Kokoro Health | `8880` | `/health` |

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
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper (Ubuntu) |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Legacy Piper (Alpine) |
| `migrate-raphael-voice.yml` | multi-host | Export & deploy fine-tuned voice |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS nightly training |

### Environment Variables

All voice endpoints are configured in `config.py` via environment variables with sensible defaults:

- `STT_URL` — Faster-Whisper transcription endpoint
- `TTS_URL` — Kokoro speech synthesis endpoint
- `ORIN_NANO_HOST` — resolves to `orin-nano.home` by default

## Learning Corner: Acronyms (TLAs) & Key Concepts

|

---
*Curated by Raphael from Git + RAG on 2026-12-17 12:38 AM EST.*
