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

- **Model path:** `kokoro-v1.0.onnx` — the quantized Kokoro-82M ONNX graph.
- **Voices path:** `voices-v1.0.bin` — pre-trained voice embeddings.
- **DSP config:** `raphael_dsp.json` — custom post-processing parameters (EQ, normalization, etc.).

The `get_engine()` and `get_dsp()` functions use a global-singleton pattern: on first call they load the model/config into memory; subsequent calls return the cached instance. The `apply_raphael_dsp()` function takes raw NumPy audio arrays and sample rate, applies the DSP chain, and returns encoded audio bytes.

The endpoint is exposed at `TTS_URL` (`http://orin-nano:8880/v1/audio/speech`), following the OpenAI TTS API convention so Raphael's tooling can call it interchangeably.

### Faster-Whisper STT

Faster-Whisper runs on `orin-nano` port `8001`, exposing `/v1/audio/transcriptions`. The URL is configured via the `STT_URL` environment variable in `config.py`, defaulting to `http://orin-nano.home:8001/v1/audio/transcriptions`.

### Legacy Piper TTS (Historical)

Two Ansible playbooks deployed Piper-based TTS:

- **`deploy_raphael_tts_ubuntu.yml`** — targets Ubuntu nodes (e.g., `thinkpad-p53`). Installs `onnxruntime-gpu`, downloads `en_US-amy-medium.onnx` + `.json`, creates a Python venv at `/opt/piper`, and deploys a `ThreadingHTTPServer`-based `server.py` that runs inference with `CUDAExecutionProvider`.
- **`deploy_raphael_tts_alpine.yml`** — targets Alpine-based worker nodes. Uses `apk` packages (`py3-onnxruntime`, `py3-numpy`, `espeak-ng`) for zero-compilation deployment. Includes a reference-audio extraction script (`extract_ref.sh`) that pulls a clip from YouTube via `yt-dlp` and normalizes it with `ffmpeg` for voice cloning reference.

Both playbooks deploy a `raphael_speak.py` synthesis wrapper and a systemd service named `raphael-tts`.

### Voice Migration Pipeline

The `migrate-raphael-voice.yml` playbook orchestrates the full voice lifecycle:

1. **Export** — finds the latest PyTorch Lightning `.ckpt` on `thinkpad-p53`, exports it to `raphael.onnx` via `piper.train.export_onnx`.
2. **Deploy** — copies `raphael.onnx` + `raphael.onnx.json` to `agx-orin` at `/opt/raphael-multimodal/tts/voices/`, restarts `raphael-tts`, and verifies health at `http://localhost:8880/health`.
3. **Retire** — stops and disables legacy `raphael-tts` on `thinkpad-p53` and `worker-01`.

### GPT-SoVITS Nightly Training

The `nightly-tts-train.yml` playbook configures autonomous voice optimization on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`.
- Creates a systemd oneshot service (`raphael-tts-nightly-train.service`) with `LD_LIBRARY_PATH` pointing to CUDA 12.6 and GPT-SoVITS venv libraries.
- Activates a daily timer at **03:00 AM** via `raphael-tts-nightly-train.timer`.
- Grants `maynard` passwordless `systemctl` control over `gpt-sovits-backend` and `raphael-tts` services via `/etc/sudoers.d/raphael-tts-train`.

## Deployment & Wiring

### Port Map

| Service | Port | Protocol | Host |
|---|---|---|---|
| Faster-Whisper STT | `8001` | HTTP | `orin-nano` |
| Kokoro TTS | `8880` | HTTP | `orin-nano` |
| Legacy Piper TTS | `8880` | HTTP | `agx-orin` |

### Key Paths

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/tts` | Kokoro sidecar root |
| `/opt/piper` | Legacy Piper server + venv |
| `/opt/raphael-tts` | TTS scripts, models, refs |
| `/opt/raphael-tts-dataset/train_sage` | GPT-SoVITS training |
| `/opt/gpt-sovits/venv` | GPT-SoVITS Python venv |

### Systemd Services

| Unit | Type | Host | Trigger |
|---|---|---|---|
| `raphael-tts` | long-running | `orin-nano`, `agx-orin` | boot |
| `raphael-tts-nightly-train` | oneshot | `orin-nano` | 03:00 timer |
| `raphael-tts-nightly-train.timer` | timer | `orin-nano` | daily |

### Environment Variables (from `config.py`)

- `STT_URL` — defaults to `http://orin-nano.home:8001/v1/audio/transcriptions`
- `TTS_URL` — defaults to `http://orin-nano

---
*Curated by Raphael from Git + RAG on 2026-12-15 07:05 PM EST.*
