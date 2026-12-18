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

On first request, `get_engine()` instantiates `Kokoro(MODEL_PATH, VOICES_PATH)` and `get_dsp()` loads the JSON DSP config. The `apply_raphael_dsp()` function post-processes raw audio arrays before encoding to bytes. This lazy pattern avoids blocking systemd startup on model loading.

### STT Endpoint

`STT_URL` is set in `config.py` to `http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions`. The endpoint accepts audio files and returns transcribed text using an OpenAI-compatible API shape, making it a drop-in replacement for any OpenAI Whisper client.

### TTS Endpoint

`TTS_URL` resolves to `http://{ORIN_NANO_HOST}:8880/v1/audio/speech`. Callers POST text and receive synthesized audio bytes.

### Legacy Piper Pipeline

The original Piper-based TTS deployed across multiple hosts:

| Host | Playbook | Directory |
|---|---|---|
| `thinkpad-p53` | `deploy_raphael_tts_ubuntu.yml` | `/opt/piper` |
| `worker-01` | `deploy_raphael_tts_alpine.yml` | `/opt/raphael-tts` |
| `agx-orin` | `migrate-raphael-voice.yml` | `/opt/raphael-multimodal/tts/voices` |

The Ubuntu playbook installs `onnxruntime-gpu` in a venv at `/opt/piper/venv`, downloads the `en_US-amy-medium` ONNX model, and deploys a `server.py` that uses `CUDAExecutionProvider` with CPU fallback. The Alpine playbook uses native `py3-onnxruntime` packages (zero C++ compilation) and includes a reference audio extractor script that pulls a clip from YouTube via `yt-dlp`, applies highpass/lowpass filtering and loudness normalization via `ffmpeg`, and saves a clean 22050 Hz mono WAV for voice cloning reference.

### Voice Fine-Tuning & Export

The `migrate-raphael-voice.yml` playbook orchestrates the full voice migration:

1. **Export** — Finds the latest PyTorch Lightning `.ckpt` on `thinkpad-p53`, exports it to `raphael.onnx` via `piper.train.export_onnx`, and fetches artifacts to `ai-master` staging at `/tmp/raphael-voice/`.
2. **Deploy** — Copies `raphael.onnx` + `raphael.onnx.json` to `agx-orin` at `/opt/raphael-multimodal/tts/voices/`, restarts `raphael-tts`, and verifies health at `http://localhost:8880/health`.
3. **Retire** — Stops and disables legacy `raphael-tts` on `thinkpad-p53` and `worker-01`.

### GPT-SoVITS Nightly Training

The `nightly-tts-train.yml` playbook configures autonomous voice optimization on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`
- Creates a sudoers rule at `/etc/sudoers.d/raphael-tts-train` granting `maynard` passwordless `systemctl` control over `gpt-sovits-backend` and `raphael-tts` only
- Installs a `Type=oneshot` systemd service (`raphael-tts-nightly-train.service`) with CUDA library paths pointing to the GPT-SoVITS venv at `/opt/gpt-sovits/venv`
- Activates a daily timer at **03:00 AM** via `raphael-tts-nightly-train.timer`

## Deployment & Wiring

### Ports

| Port | Service | Protocol |
|---|---|---|
| `8001` | Faster-Whisper STT | HTTP |
| `8880` | Kokoro TTS / legacy Piper | HTTP |

### Systemd Units

| Unit | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `orin-nano`, `agx-orin` | service | on-demand |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | 03:00 timer |
| `gpt-sovits-backend` | `orin-nano` | service | manual/timer |

### Key Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-kokoro.yml` | `orin-nano` | Deploy Kokoro-82M sidecar |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper + training |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Legacy Alpine Piper |
| `migrate-raphael-voice.yml` | multi-host | Export & deploy fine-tuned voice |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS nightly optimizer |

### Environment Variables (config.py)

```
STT_URL =

---
*Curated by Raphael from Git + RAG on 2026-12-18 03:25 AM EST.*
