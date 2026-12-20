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

```python
MODEL_PATH  = "/opt/raphael-multimodal/tts/kokoro-v1.0.onnx"
VOICES_PATH = "/opt/raphael-multimodal/tts/voices-v1.0.bin"
DSP_PATH    = "/opt/raphael-multimodal/tts/raphael_dsp.json"
```

On first request, `get_engine()` instantiates `Kokoro(MODEL_PATH, VOICES_PATH)` and `get_dsp()` loads the JSON DSP config. The `apply_raphael_dsp()` function post-processes raw audio arrays before encoding to bytes. The endpoint is exposed at `TTS_URL` (`http://orin-nano:8880/v1/audio/speech`).

### STT Endpoint

Configured in `config.py`:

```python
STT_URL = os.getenv("STT_URL",
    f"http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions")
```

This follows the OpenAI Whisper API contract, making it a drop-in replacement for any client expecting that schema.

### Legacy Piper TTS (Historical)

Two Ansible playbooks deployed Piper on different OS families:

- **`deploy_raphael_tts_ubuntu.yml`** — targets `thinkpad-p53`; installs `onnxruntime-gpu` in a venv at `/opt/piper/venv`, downloads `en_US-amy-medium.onnx`, and deploys a `ThreadingHTTPServer`-based `server.py` that uses `espeak-ng` for phoneme ID mapping and CUDA inference.
- **`deploy_raphael_tts_alpine.yml`** — targets `worker-01`; uses `apk` packages (`py3-onnxruntime`, `espeak-ng`) for a zero-compilation Alpine deployment at `/opt/raphael-tts`.

Both playbooks also deploy a reference-audio extraction script (`extract_ref.sh`) that pulls a clip from YouTube via `yt-dlp`, applies highpass/lowpass/loudnorm filtering with `ffmpeg`, and saves a clean 22050 Hz mono WAV for voice cloning reference.

### Voice Migration Playbook

`migrate-raphael-voice.yml` orchestrates a three-host pipeline:

1. **thinkpad-p53** — finds the latest PyTorch Lightning `.ckpt`, exports it to `raphael.onnx` via `piper.train.export_onnx`, and fetches the artifacts to the control node.
2. **agx-orin** — copies `raphael.onnx` + `.onnx.json` into `/opt/raphael-multimodal/tts/voices/`, restarts `raphael-tts`, and verifies health at `http://localhost:8880/health`.
3. **worker-01** — stops and disables the legacy `raphael-tts` service.

### Nightly GPT-SoVITS Training

`nightly-tts-train.yml` deploys an autonomous voice optimizer on `orin-nano`:

- **Script**: `autonomous_voice_optimizer.py` at `/opt/raphael-tts-dataset/train_sage/`
- **Venv**: `/opt/gpt-sovits/venv`
- **Systemd service**: `raphael-tts-nightly-train.service` (type `oneshot`, user `maynard`)
- **Timer**: `raphael-tts-nightly-train.timer` fires daily at **03:00 AM**
- **Sudoers**: `/etc/sudoers.d/raphael-tts-train` grants `maynard` passwordless `systemctl` control over `gpt-sovits-backend` and `raphael-tts` only

The service sets `LD_LIBRARY_PATH` to include CUDA 12.6 libraries for aarch64, ensuring GPU-accelerated training on the Orin Nano's ARM GPU.

## Deployment & Wiring

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8001` | Faster-Whisper STT | HTTP (OpenAI-compat) |
| `8880` | Kokoro TTS / legacy Piper | HTTP |

### Systemd Units

| Unit | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `orin-nano`, `agx-orin` | service | on-demand |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | timer 03:00 |
| `raphael-tts-nightly-train.timer` | `orin-nano` | timer | daily |

### Key Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-kokoro.yml` | `orin-nano` | Deploy Kokoro-82M sidecar |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper + GPU venv |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Legacy Piper (Alpine) |
| `migrate-raphael-voice.yml` | multi-host | Export & deploy fine-tuned voice |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS nightly training |

### Environment Variables

All voice endpoints are configured in `config.py` and overridable via `.env`:

- `STT_URL` — Faster-Whisper transcription endpoint
- `TTS_URL` — Kokoro/Piper speech synthesis

---
*Curated by Raphael from Git + RAG on 2026-12-19 09:09 PM EST.*
