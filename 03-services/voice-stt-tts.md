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
- **`DSP_PATH`** → `raphael_dsp.json` — custom post-processing config (EQ, normalization, etc.)

The `get_engine()` and `get_dsp()` functions use a global-singleton pattern: the first HTTP request triggers model loading; subsequent requests reuse the in-memory instance. The `apply_raphael_dsp()` function takes raw NumPy audio arrays and the sample rate, applies the DSP chain from the JSON config, and returns encoded audio bytes.

The service is exposed at `TTS_URL` (`http://orin-nano:8880/v1/audio/speech`), following the OpenAI TTS API convention.

### Faster-Whisper STT

Faster-Whisper runs on `orin-nano` port `8001`, exposing `/v1/audio/transcriptions`. It accepts audio input and returns text transcripts via an OpenAI-compatible API. The URL is configured in `config.py` as:

```python
STT_URL = os.getenv("STT_URL", f"http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions")
```

### Legacy Piper TTS (Historical)

Two [Ansible](/glossary#ansible) playbooks deployed Piper-based [TTS](/glossary#tts):

- **`deploy_raphael_tts_ubuntu.yml`** — targets Ubuntu nodes (default: `thinkpad-p53`). Installs `onnxruntime-gpu`, `espeak-ng`, `ffmpeg`, and `yt-dlp` via apt. Creates a Python venv at `/opt/piper/venv`, downloads the `en_US-amy-medium` ONNX model, and deploys a `ThreadingHTTPServer`-based TTS server at `/opt/piper/server.py` using CUDA execution provider.

- **`deploy_raphael_tts_alpine.yml`** — targets Alpine-based worker nodes (default: `worker-01`). Uses `apk` for zero-compilation native packages (`py3-onnxruntime`, `py3-numpy`, `espeak-ng`). Deploys to `/opt/raphael-tts` with a reference audio extraction script that pulls a clip from YouTube, applies highpass/lowpass filtering and loudness normalization via ffmpeg.

Both playbooks include a reference audio extractor (`extract_ref.sh`) that downloads a Predator movie clip, filters it to 22050 Hz mono, and saves it as `raphael_ref_predator.wav` for voice cloning reference.

### Voice Fine-Tuning & Export

The **`migrate-raphael-voice.yml`** playbook orchestrates the full voice migration pipeline:

1. **Export on `thinkpad-p53`**: Finds the latest PyTorch Lightning checkpoint (`.ckpt`), exports it to `raphael.onnx` via `piper.train.export_onnx`, copies the config JSON alongside it, and fetches both files to the Ansible control node.
2. **Deploy to `agx-orin`**: Copies `raphael.onnx` and `raphael.onnx.json` to `/opt/raphael-multimodal/tts/voices/`, restarts the `raphael-tts` systemd service, and verifies health at `http://localhost:8880/health`.
3. **Retire legacy**: Stops and disables `raphael-tts` on `thinkpad-p53` and `worker-01`.

### GPT-SoVITS Nightly Training

The **`nightly-tts-train.yml`** playbook configures autonomous voice optimization on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`
- Creates a sudoers rule allowing `maynard` to control `gpt-sovits-backend` and `raphael-tts` services without password
- Installs a systemd oneshot service (`raphael-tts-nightly-train.service`) with CUDA library paths configured for Python 3.10 on aarch64
- Activates a daily timer at **03:00 AM** via `raphael-tts-nightly-train.timer`

## Deployment & Wiring

### Ports & Endpoints

| Endpoint | Port | Protocol |
|---|---|---|
| STT (Faster-Whisper) | `8001` | HTTP REST |
| TTS (Kokoro-82M) | `8880` | HTTP REST |
| TTS health check | `8880/health` | HTTP GET |

### Systemd Services

| Service | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `orin-nano` | long-running | Manual/boot |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | 03:00 timer |
| `gpt-sovits-backend` | `orin-nano` | long-running | Manual/boot |

### Key Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-kokoro.yml` | `orin-nano` | Deploy Kokoro sidecar |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper (Ubuntu) |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Legacy Piper (Alpine) |
| `m

---
*Curated by Raphael from Git + RAG on 2026-12-14 05:59 AM EST.*
