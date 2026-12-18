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
- **`VOICES_PATH`** → `voices-v1.0.bin` — voice embedding binary
- **`DSP_PATH`** → `raphael_dsp.json` — custom post-processing config

The `get_engine()` and `get_dsp()` functions initialize on first call, avoiding cold-start penalties. The `apply_raphael_dsp()` function applies the DSP chain to raw audio arrays before encoding to bytes.

### STT Endpoint

Configured via `config.py`:

```
STT_URL = http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions
TTS_URL = http://{ORIN_NANO_HOST}:8880/v1/audio/speech
```

Both resolve through environment variables, defaulting to `orin-nano.home`.

### Legacy Piper Deployment

The original Piper TTS was deployed via two Ansible playbooks targeting different OS families:

- **`deploy_raphael_tts_ubuntu.yml`** — targets `thinkpad-p53`, installs `onnxruntime-gpu` in a venv at `/opt/piper`, downloads `en_US-amy-medium.onnx`, and deploys a `ThreadingHTTPServer`-based Python server using CUDA execution provider.
- **`deploy_raphael_tts_alpine.yml`** — targets `worker-01`, uses `apk` packages (`py3-onnxruntime`, `espeak-ng`) for zero-compilation native Alpine deployment at `/opt/raphael-tts`.

Both playbooks include a reference audio extraction script (`extract_ref.sh`) that pulls a YouTube clip via `yt-dlp`, normalizes it with `ffmpeg` (highpass/lowpass/loudnorm), and saves a clean WAV for voice cloning reference.

### Voice Migration Pipeline

The `migrate-raphael-voice.yml` playbook orchestrates a three-host workflow:

1. **thinkpad-p53** — finds the latest PyTorch Lightning `.ckpt`, exports to `raphael.onnx` via `piper.train.export_onnx`, fetches artifacts to control node
2. **agx-orin** — receives `raphael.onnx` + config, restarts `raphael-tts` systemd service, verifies health at `:8880/health`
3. **worker-01** — stops and disables legacy `raphael-tts` service

### Nightly GPT-SoVITS Training

The `nightly-tts-train.yml` playbook configures autonomous voice optimization on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`
- Uses a venv at `/opt/gpt-sovits/venv` with CUDA library paths for aarch64
- Creates a sudoers drop-in (`/etc/sudoers.d/raphael-tts-train`) allowing `maynard` to start/stop/restart `gpt-sovits-backend` and `raphael-tts` without password
- Installs a `oneshot` systemd service (`raphael-tts-nightly-train.service`) triggered by a daily timer at **03:00 AM**

## Deployment & Wiring

### Ports & Endpoints

| Port | Service | Protocol |
|---|---|---|
| `8001` | Faster-Whisper STT | HTTP (OpenAI-compat) |
| `8880` | Kokoro TTS / Piper TTS | HTTP |

### Systemd Services

| Unit | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `orin-nano`, `agx-orin` | service | manual/boot |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | 03:00 timer |
| `gpt-sovits-backend` | `orin-nano` | service | manual/boot |

### Key Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-kokoro.yml` | `orin-nano` | Deploy Kokoro sidecar |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper + GPU |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Legacy Piper native |
| `migrate-raphael-voice.yml` | multi-host | Export & deploy fine-tuned voice |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS nightly training |

### Environment Variables

All voice endpoints are configured in `config.py` via environment variables with sensible defaults:

- `ORIN_NANO_HOST` → defaults to `orin-nano.home`
- `STT_URL` → `http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions`
- `TTS_URL` → `http://{ORIN_NANO_HOST}:8880/v1/audio/speech`

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **STT** | Speech-to-Text — converting spoken audio into written text |
| **TTS** | Text-to-Speech — converting written text into spoken audio |
| **ONNX** | Open Neural Network Exchange — an open format for representing ML models, enabling cross-platform inference |
| **DSP

---
*Curated by Raphael from Git + RAG on 2026-12-18 01:08 PM EST.*
