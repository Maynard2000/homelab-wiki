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

On first request, `get_engine()` instantiates `Kokoro(MODEL_PATH, VOICES_PATH)` and `get_dsp()` loads the JSON DSP config. The `apply_raphael_dsp()` function post-processes raw audio arrays before encoding to bytes. The service listens on port **8880** and exposes `/v1/audio/speech` (matching `TTS_URL` in `config.py`) and a `/health` endpoint.

### STT — Faster-Whisper

Faster-Whisper runs on `orin-nano` at port **8001**, exposing an OpenAI-compatible `/v1/audio/transcriptions` endpoint. The URL is configured via the `STT_URL` environment variable in `config.py`:

```python
STT_URL = os.getenv("STT_URL", f"http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions")
```

### Legacy Piper TTS

The original Piper deployment used `en_US-amy-medium` ONNX models served via a `ThreadingHTTPServer` on Ubuntu nodes. The server at `/opt/piper/server.py` loaded the model with `CUDAExecutionProvider` fallback to `CPUExecutionProvider`, used `espeak-ng` for phoneme ID mapping, and synthesized audio via ONNX Runtime inference. A parallel Alpine variant (`deploy_raphael_tts_alpine.yml`) deployed the same pipeline using `apk` packages (`py3-onnxruntime`, `py3-numpy`, `espeak-ng`) for zero-compilation installs.

### GPT-SoVITS Nightly Training

The `nightly-tts-train.yml` playbook deploys an autonomous voice optimizer on `orin-nano`. It installs `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/` and configures a systemd oneshot service (`raphael-tts-nightly-train.service`) triggered daily at **03:00 AM** via a timer. The service runs under user `maynard` with CUDA library paths pointing to the GPT-SoVITS venv at `/opt/gpt-sovits/venv`. A sudoers rule (`/etc/sudoers.d/raphael-tts-train`) grants passwordless `systemctl` control over `gpt-sovits-backend` and `raphael-tts` services only.

## Deployment & Wiring

### Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Piper TTS + venv |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Alpine Piper |
| `migrate-raphael-voice.yml` | `thinkpad-p53` → `agx-orin` | Voice export |
| `deploy-orin-kokoro.yml` | `orin-nano` | Kokoro sidecar |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS timer |

### Voice Migration Pipeline

The `migrate-raphael-voice.yml` playbook executes a three-host pipeline:

1. **thinkpad-p53**: Finds the latest PyTorch Lightning `.ckpt` checkpoint, exports it to `raphael.onnx` via `piper.train.export_onnx`, copies the config JSON alongside, and fetches both artifacts to the Ansible control node at `/tmp/raphael-voice/`.
2. **agx-orin**: Copies `raphael.onnx` and `raphael.onnx.json` to `/opt/raphael-multimodal/tts/voices/`, restarts `raphael-tts`, and verifies health via `http://localhost:8880/health` with retry logic.
3. **worker-01**: Stops and disables the legacy `raphael-tts` service (retirement).

### Key Ports & URLs

| Variable | Default URL |
|---|---|
| `STT_URL` | `http://orin-nano:8001/v1/audio/transcriptions` |
| `TTS_URL` | `http://orin-nano:8880/v1/audio/speech` |

### Systemd Services

| Service | Host | Type |
|---|---|---|
| `raphael-tts` | `orin-nano` | long-running |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot + timer |
| `gpt-sovits-backend` | `orin-nano` | long-running |

The `raphael-tts-nightly-train.service` is a `Type=oneshot` unit with `After=network.target`, running the autonomous optimizer script. Its companion timer fires daily at 03:00. The sudoers drop-in ensures the training script can restart both `gpt-sovits-backend` and `raphael-tts` without interactive password prompts.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio

---
*Curated by Raphael from Git + RAG on 2026-12-20 05:09 PM EST.*
