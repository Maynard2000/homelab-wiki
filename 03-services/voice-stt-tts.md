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

- **`get_engine()`** — instantiates `Kokoro(MODEL_PATH, VOICES_PATH)` on first call, caching the result in `_kokoro`.
- **`get_dsp()`** — reads `raphael_dsp.json` on first call, caching in `_dsp`.
- **`apply_raphael_dsp(audio, sr)`** — post-processes raw NumPy audio arrays through the DSP config before encoding to bytes.

Model paths are templated via Ansible (`{{ kokoro_dir }}`) and resolve to `/opt/raphael-multimodal/tts`. The service listens on port **8880** and exposes a `/health` endpoint for verification.

### STT Endpoint

Configured in `config.py` as:

```
STT_URL = http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions
```

This follows the OpenAI Whisper API contract, making it a drop-in replacement for any client expecting OpenAI's transcription endpoint.

### TTS URL

```
TTS_URL = http://{ORIN_NANO_HOST}:8880/v1/audio/speech
```

Both URLs are overridable via `.env` on the runner host.

### Legacy Piper Pipeline

The original Piper deployment used two Ansible playbooks:

- **`deploy_raphael_tts_ubuntu.yml`** — targets `thinkpad-p53`, installs `onnxruntime-gpu` in a venv at `/opt/piper/venv`, downloads `en_US-amy-medium.onnx`, and deploys a `ThreadingHTTPServer`-based synthesis wrapper using `espeak-ng` for phoneme ID mapping.
- **`deploy_raphael_tts_alpine.yml`** — targets Alpine-based worker nodes (`worker-01`), uses `apk` for native packages (`py3-onnxruntime`, `espeak-ng`), and deploys a similar synthesis script under `/opt/raphael-tts`.

Both playbooks also deploy an **Episode 1 YouTube reference audio extractor** (`extract_ref.sh`) that uses `yt-dlp` + `ffmpeg` to pull a clean 19-second reference clip for voice cloning.

### Voice Migration Playbook

`migrate-raphael-voice.yml` orchestrates a three-host workflow:

1. **thinkpad-p53** — finds the latest PyTorch Lightning `.ckpt`, exports it to `raphael.onnx` via `piper.train.export_onnx`, then fetches the artifacts to the control node.
2. **agx-orin** — copies `raphael.onnx` + `raphael.onnx.json` to `/opt/raphael-multimodal/tts/voices/`, restarts `raphael-tts`, and verifies health at `localhost:8880/health`.
3. **worker-01** — stops and disables the legacy `raphael-tts` service.

### Nightly GPT-SoVITS Training

`nightly-tts-train.yml` deploys an autonomous voice optimizer on `orin-nano`:

- Script: `/opt/raphael-tts-dataset/train_sage/autonomous_voice_optimizer.py`
- Virtualenv: `/opt/gpt-sovits/venv`
- Systemd service: `raphael-tts-nightly-train.service` (type `oneshot`)
- Timer: `raphael-tts-nightly-train.timer` — fires daily at **03:00 AM**
- Sudoers rule grants `maynard` passwordless control over `gpt-sovits-backend` and `raphael-tts` services only.

## Deployment & Wiring

### Ports

| Port | Service | Protocol |
|---|---|---|
| `8001` | Faster-Whisper STT | HTTP (OpenAI-compat) |
| `8880` | Kokoro / Piper TTS | HTTP (OpenAI-compat) |

### Systemd Units

| Unit | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `orin-nano`, `agx-orin` | long-running | boot |
| `raphael-tts-nightly-train.service` | `orin-nano` | oneshot | timer 03:00 |
| `raphael-tts-nightly-train.timer` | `orin-nano` | timer | daily |

### Key Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-kokoro.yml` | `orin-nano` | Deploy Kokoro-82M sidecar |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper + training env |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Legacy Alpine Piper |
| `migrate-raphael-voice.yml` | multi-host | Export & deploy fine-tuned voice |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS nightly optimizer |
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` | Tier-0 service consolidation |

### Environment Variables (config.py)

| Variable | Default |
|---|---|
| `STT_URL` | `http://orin-nano.home:8001/v1/audio/transcriptions` |
| `TTS_URL` | `http://orin-nano.home:8880/v1/audio/speech` |

Both resolve through `

---
*Curated by Raphael from Git + RAG on 2026-12-19 11:25 AM EST.*
