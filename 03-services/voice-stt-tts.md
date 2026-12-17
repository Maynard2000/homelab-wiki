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

Configured via `config.py`:

```python
STT_URL = os.getenv("STT_URL",
    f"http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions")
```

Faster-Whisper exposes an OpenAI-compatible `/v1/audio/transcriptions` endpoint, making it a drop-in replacement for any client expecting the OpenAI audio API.

### TTS Endpoint

```python
TTS_URL = os.getenv("TTS_URL",
    f"http://{ORIN_NANO_HOST}:8880/v1/audio/speech")
```

Both URLs resolve to `orin-nano.home` by default, overridable via `.env`.

### Legacy Piper Pipeline

Two Ansible playbooks deploy the original Piper stack:

- **`deploy_raphael_tts_ubuntu.yml`** — targets Ubuntu nodes (e.g., ThinkPad P53). Installs `onnxruntime-gpu`, `espeak-ng`, `ffmpeg`, creates a venv at `/opt/piper/venv`, downloads `en_US-amy-medium.onnx`, and deploys a `ThreadingHTTPServer`-based synthesis server at `/opt/piper/server.py`. The server uses `CUDAExecutionProvider` with CPU fallback and converts text to phoneme IDs via `espeak-ng --ipa=3`.

- **`deploy_raphael_tts_alpine.yml`** — targets Alpine-based worker nodes. Uses `apk` for native packages (`py3-onnxruntime`, `py3-numpy`, `espeak-ng`), deploys to `/opt/raphael-tts`, and includes a reference audio extractor script (`extract_ref.sh`) that pulls a YouTube clip via `yt-dlp` and normalizes it with `ffmpeg` (highpass 120 Hz, lowpass 8 kHz, loudness normalization).

### Voice Migration Playbook

**`migrate-raphael-voice.yml`** orchestrates the full voice lifecycle across three hosts:

1. **thinkpad-p53**: Finds the latest PyTorch Lightning `.ckpt` checkpoint, exports it to `raphael.onnx` via `piper.train.export_onnx`, fetches the artifacts to the control node, then stops and disables the legacy `raphael-tts` service.
2. **agx-orin**: Copies `raphael.onnx` + `raphael.onnx.json` to `/opt/raphael-multimodal/tts/voices/`, restarts `raphael-tts`, and verifies health at `http://localhost:8880/health`.
3. **worker-01**: Stops and disables any remaining legacy `raphael-tts` service (idempotent, `ignore_unreachable`).

### Nightly GPT-SoVITS Training

**`nightly-tts-train.yml`** deploys an autonomous voice optimizer on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`.
- Creates a sudoers rule (`/etc/sudoers.d/raphael-tts-train`) granting `maynard` passwordless `systemctl` control over `gpt-sovits-backend` and `raphael-tts` only.
- Installs a **oneshot** systemd service (`raphael-tts-nightly-train.service`) with `LD_LIBRARY_PATH` pointing to CUDA 12.6 and GPT-SoVITS venv libraries.
- Activates a daily **03:00 AM timer** (`raphael-tts-nightly-train.timer`).

## Deployment & Wiring

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8001` | Faster-Whisper STT | HTTP (OpenAI-compat) |
| `8880` | Kokoro TTS / Piper TTS | HTTP |

### Systemd Units

| Unit | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `orin-nano`, `agx-orin` | long-running | boot / manual |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | 03:00 timer |
| `gpt-sovits-backend` | `orin-nano` | long-running | manual / training |

### Key Directories

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/tts/` | Kokoro model, voices, DSP |
| `/opt/piper/` | Legacy Piper server + venv |
| `/opt/raphael-tts/` | Alpine TTS scripts, refs |
| `/opt/raphael-tts-dataset/train_sage/` | GPT-SoVITS training |
| `/opt/gpt-sovits/venv/` | GPT-SoVITS Python env |

### Playbook Summary

| Playbook |

---
*Curated by Raphael from Git + RAG on 2026-12-17 05:16 AM EST.*
