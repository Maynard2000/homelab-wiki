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

On first request, `get_engine()` instantiates a `Kokoro` object from the model and voices files. `get_dsp()` loads the JSON DSP config. The `apply_raphael_dsp()` function post-processes raw audio arrays with custom equalization and normalization before encoding to bytes.

### STT Endpoint

Configured in `config.py`:

```python
STT_URL = os.getenv("STT_URL",
    f"http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions")
TTS_URL = os.getenv("TTS_URL",
    f"http://{ORIN_NANO_HOST}:8880/v1/audio/speech")
```

Both resolve to `orin-nano.home` by default. The STT service exposes an OpenAI-compatible `/v1/audio/transcriptions` endpoint, making it a drop-in replacement for any client expecting the OpenAI Whisper API.

### Legacy Piper TTS (Historical)

The original Piper deployment used `en_US-amy-medium` as a base voice. Two Ansible playbooks handled distribution:

- **`deploy_raphael_tts_ubuntu.yml`** — targets Ubuntu nodes (e.g., ThinkPad P53). Installs `onnxruntime-gpu`, creates a venv at `/opt/piper/venv`, downloads the ONNX model to `/opt/piper/voices/`, and deploys a `server.py` that runs an ONNX inference session with `CUDAExecutionProvider`.
- **`deploy_raphael_tts_alpine.yml`** — targets Alpine-based worker nodes (e.g., `worker-01`). Uses `apk` packages (`py3-onnxruntime`, `py3-numpy`, `espeak-ng`) for zero-compilation deployment to `/opt/raphael-tts`.

Both playbooks also deploy a reference audio extraction script (`extract_ref.sh`) that pulls a short clip from YouTube via `yt-dlp`, applies highpass/lowpass filtering and loudness normalization via `ffmpeg`, and saves a clean reference WAV for voice cloning experiments.

### Voice Migration Pipeline

The `migrate-raphael-voice.yml` playbook orchestrates a three-host workflow:

1. **thinkpad-p53** — finds the latest PyTorch Lightning checkpoint (`.ckpt`), exports it to `raphael.onnx` via `piper.train.export_onnx`, and fetches the artifacts to the Ansible control node.
2. **agx-orin** — receives `raphael.onnx` + `raphael.onnx.json` into `/opt/raphael-multimodal/tts/voices/`, restarts the `raphael-tts` systemd service, and verifies health at `http://localhost:8880/health`.
3. **worker-01** — stops and disables the legacy `raphael-tts` service (cleanup).

### Nightly GPT-SoVITS Training

The `nightly-tts-train.yml` playbook configures autonomous voice optimization on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`.
- Creates a sudoers rule (`/etc/sudoers.d/raphael-tts-train`) allowing user `maynard` to start/stop/restart `gpt-sovits-backend` and `raphael-tts` without a password.
- Installs a `oneshot` systemd service (`raphael-tts-nightly-train.service`) with CUDA library paths pointing into the GPT-SoVITS venv at `/opt/gpt-sovits/venv`.
- Activates a daily timer at **03:00 AM** via `raphael-tts-nightly-train.timer`.

## Deployment & Wiring

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8001` | Faster-Whisper STT | HTTP (OpenAI-compat) |
| `8880` | Kokoro TTS / Piper TTS | HTTP |

### Systemd Units

| Unit | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `orin-nano`, `agx-orin` | long-running | manual/boot |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | 03:00 timer |
| `gpt-sovits-backend` | `orin-nano` | long-running | manual/boot |

### Key Directories

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/tts/` | Kokoro model, voices, DSP config |
| `/opt/piper/` | Legacy Piper venv, voices, server |
| `/opt/raphael-tts/` | Alpine TTS scripts, refs, output |
| `/opt/raphael-tts-dataset/train_sage/` | GPT-SoVITS training scripts |
| `/opt/gpt-sovits/venv/` | GPT-SoVITS Python venv |

### Relevant Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-kokoro.yml` | `orin-nano` |

---
*Curated by Raphael from Git + RAG on 2026-12-19 09:04 AM EST.*
