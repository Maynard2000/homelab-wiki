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

- **`_kokoro`** — the `Kokoro` engine instance, initialized from `kokoro-v1.0.onnx` and `voices-v1.0.bin` on first call to `get_engine()`.
- **`_dsp`** — a dictionary loaded from `raphael_dsp.json`, applied via `apply_raphael_dsp()` to shape the output audio (equalization, normalization, or custom post-processing).

The endpoint at `TTS_URL` (`http://orin-nano:8880/v1/audio/speech`) accepts text input and returns synthesized audio bytes.

### Legacy Piper TTS

Deployed via `deploy_raphael_tts_ubuntu.yml` and `deploy_raphael_tts_alpine.yml`, the Piper stack uses:

- **Model**: `en_US-amy-medium.onnx` + `.onnx.json` config
- **Phonemizer**: `espeak-ng` for text-to-phoneme conversion
- **Inference**: `onnxruntime` with `CUDAExecutionProvider` (Ubuntu) or native `py3-onnxruntime` (Alpine)
- **Directory**: `/opt/piper/` (Ubuntu) or `/opt/raphael-tts/` (Alpine)

The Ubuntu playbook creates a Python virtual environment at `/opt/piper/venv` with `onnxruntime-gpu` and deploys a `server.py` that runs a `ThreadingHTTPServer` on port `8880`. The Alpine variant uses system packages (`apk`) for zero-compilation deployment.

### Voice Fine-Tuning & Migration

The `migrate-raphael-voice.yml` playbook handles the full lifecycle:

1. **Export** — finds the latest PyTorch Lightning checkpoint (`.ckpt`) on `thinkpad-p53`, exports it to `raphael.onnx` via `piper.train.export_onnx`.
2. **Deploy** — copies `raphael.onnx` and `raphael.onnx.json` to `agx-orin` at `/opt/raphael-multimodal/tts/voices/`.
3. **Restart** — restarts `raphael-tts` on `agx-orin`, verifies health at `http://localhost:8880/health`.
4. **Retire** — stops and disables legacy `raphael-tts` on `worker-01`.

### GPT-SoVITS Nightly Training

The `nightly-tts-train.yml` playbook configures autonomous voice optimization on `orin-nano`:

- **Script**: `autonomous_voice_optimizer.py` deployed to `/opt/raphael-tts-dataset/train_sage/`
- **Virtual environment**: `/opt/gpt-sovits/venv`
- **Systemd service**: `raphael-tts-nightly-train.service` (Type=oneshot)
- **Timer**: `raphael-tts-nightly-train.timer` fires daily at 03:00 AM
- **Sudoers**: `maynard` granted passwordless `systemctl` control for `gpt-sovits-backend` and `raphael-tts` only

The `LD_LIBRARY_PATH` includes CUDA 12.6 libraries for aarch64, cuDSS, and cuSPARSELt.

## Deployment & Wiring

### Ports & Endpoints

| Service | Port | Endpoint |
|---|---|---|
| STT (Faster-Whisper) | `8001` | `/v1/audio/transcriptions` |
| TTS (Kokoro/Piper) | `8880` | `/v1/audio/speech` |
| TTS Health | `8880` | `/health` |

### Environment Variables (config.py)

```python
STT_URL = os.getenv("STT_URL", f"http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions")
TTS_URL = os.getenv("TTS_URL", f"http://{ORIN_NANO_HOST}:8880/v1/audio/speech")
```

Both default to `orin-nano.home` and can be overridden via `.env`.

### Systemd Services

| Service | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `agx-orin` | daemon | manual/restart |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | timer (03:00) |
| `gpt-sovits-backend` | `orin-nano` | daemon | manual/restart |

### Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Deploy Piper TTS server |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Deploy native Alpine TTS |
| `migrate-raphael-voice.yml` | `thinkpad-p53`, `agx-orin`, `worker-01` | Export, deploy, retire voice |
| `nightly-tts-train.yml` | `orin-nano` | Configure GPT-SoVITS nightly training |

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **STT** — Speech-to-Text. Converting spoken audio into written text.
- **TTS** — Text-to-Speech. Converting written text into spoken audio.
- **ONNX** — Open Neural Network Exchange. An open format for representing machine learning models, enabling

---
*Curated by Raphael from Git + RAG on 2026-12-18 04:10 AM EST.*
