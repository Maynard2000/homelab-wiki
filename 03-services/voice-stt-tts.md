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

- **`MODEL_PATH`** — `kokoro-v1.0.onnx` (the quantized Kokoro-82M model)
- **`VOICES_PATH`** — `voices-v1.0.bin` (voice embedding binary)
- **`DSP_PATH`** — `raphael_dsp.json` (custom post-processing config)

Two global singletons (`_kokoro`, `_dsp`) are initialized on first request via `get_engine()` and `get_dsp()`. The `apply_raphael_dsp()` function reads the DSP config and applies signal-processing transformations to the raw audio array before encoding it to bytes for the HTTP response.

The endpoint is exposed at `TTS_URL` (`http://orin-nano:8880/v1/audio/speech`), following the OpenAI TTS API convention so Raphael's tooling can call it interchangeably.

### STT — Faster-Whisper

Faster-Whisper runs on `orin-nano` port `8001`, exposing `/v1/audio/transcriptions`. The URL is configured in `config.py` as:

```python
STT_URL = os.getenv("STT_URL", f"http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions")
```

This provides an OpenAI-compatible transcription endpoint that Raphael uses to convert voice input to text.

### Legacy Piper TTS (Historical)

The original Piper deployment used `en_US-amy-medium` as the base voice. Two Ansible playbooks handled deployment:

- **`deploy_raphael_tts_ubuntu.yml`** — targeted `thinkpad-p53`, installed `onnxruntime-gpu` in a venv at `/opt/piper`, downloaded the ONNX model, and deployed a `server.py` HTTP server using `ThreadingHTTPServer` with CUDA execution provider.
- **`deploy_raphael_tts_alpine.yml`** — targeted Alpine-based worker nodes, using `py3-onnxruntime` and `espeak-ng` for phoneme generation without C++ compilation.

Both playbooks created `/opt/raphael-tts` with subdirectories for `models`, `refs`, `output`, and `scripts`.

### Voice Fine-Tuning & Migration

The `migrate-raphael-voice.yml` playbook documents the full voice migration pipeline:

1. **Export** — Finds the latest PyTorch Lightning `.ckpt` on `thinkpad-p53`, exports it to `raphael.onnx` via `piper.train.export_onnx`, and fetches artifacts to staging.
2. **Deploy** — Copies `raphael.onnx` + `raphael.onnx.json` to `agx-orin` at `/opt/raphael-multimodal/tts/voices`, restarts `raphael-tts`, and verifies health at `http://localhost:8880/health`.
3. **Retire** — Stops and disables legacy `raphael-tts` on `thinkpad-p53` and `worker-01`.

### GPT-SoVITS Nightly Training

The `nightly-tts-train.yml` playbook configures autonomous voice optimization on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage`
- Uses a venv at `/opt/gpt-sovits/venv` with CUDA library paths for `cudss`, `cusparselt`, and CUDA 12.6
- Creates a `raphael-tts-nightly-train` systemd oneshot service triggered by a daily timer at **03:00 AM**
- Grants `maynard` passwordless sudo for `gpt-sovits-backend` and `raphael-tts` service control via `/etc/sudoers.d/raphael-tts-train`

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
| `raphael-tts` | service | `orin-nano` | manual/boot |
| `raphael-tts-nightly-train` | oneshot | `orin-nano` | 03:00 timer |
| `gpt-sovits-backend` | service | `orin-nano` | manual/boot |

### Key Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-kokoro.yml` | `orin-nano` | Deploy Kokoro-82M sidecar |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper TTS server |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Legacy Alpine Piper TTS |
| `migrate-raphael-voice.yml` | multi-host | Export & deploy fine-tuned voice |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS nightly training |

### Config.py Integration

All voice endpoints are resolved through environment variables in `config.py`:

```python
STT

---
*Curated by Raphael from Git + RAG on 2026-12-19 05:20 PM EST.*
