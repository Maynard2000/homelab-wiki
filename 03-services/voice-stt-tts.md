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
- **`apply_raphael_dsp(audio, sr)`** — applies the DSP configuration to raw audio arrays before encoding.

Model paths are templated via Ansible (`{{ kokoro_dir }}`) and resolve to `/opt/raphael-multimodal/tts/`:

| File | Role |
|---|---|
| `kokoro-v1.0.onnx` | Quantized Kokoro-82M model |
| `voices-v1.0.bin` | Voice embedding binary |
| `raphael_dsp.json` | Custom DSP post-processing |

The service listens on port **8880** and exposes `/v1/audio/speech` (referenced by `TTS_URL` in `config.py`) and a `/health` endpoint used by Ansible verification tasks.

### STT — Faster-Whisper

Faster-Whisper runs on `orin-nano` at port **8001**, exposing an OpenAI-compatible `/v1/audio/transcriptions` endpoint. The URL is configured via the `STT_URL` environment variable in `config.py`, defaulting to `http://orin-nano.home:8001/v1/audio/transcriptions`.

### Legacy Piper TTS

The original Piper deployment used `en_US-amy-medium` as the base voice. Two Ansible playbooks handled deployment:

- **`deploy_raphael_tts_ubuntu.yml`** — targets Ubuntu nodes (e.g., ThinkPad P53). Installs `onnxruntime-gpu` in a venv at `/opt/piper`, downloads the ONNX model, and deploys a `server.py` that uses `CUDAExecutionProvider` for GPU-accelerated inference with `espeak-ng` for phoneme conversion.
- **`deploy_raphael_tts_alpine.yml`** — targets Alpine-based worker nodes. Uses `py3-onnxruntime` via `apk` (zero C++ compilation), deploys to `/opt/raphael-tts`, and includes a reference audio extraction script (`extract_ref.sh`) that pulls a YouTube clip, applies highpass/lowpass filtering and loudness normalization via `ffmpeg`, and saves a clean reference WAV.

### Voice Fine-Tuning & Migration

The **`migrate-raphael-voice.yml`** playbook orchestrates the full voice migration in three stages:

1. **Export on ThinkPad P53** — finds the latest PyTorch Lightning checkpoint (`.ckpt`), exports it to `raphael.onnx` using `piper.train.export_onnx`, and fetches the artifacts to the control node.
2. **Deploy to AGX Orin** — copies `raphael.onnx` and `raphael.onnx.json` to `/opt/raphael-multimodal/tts/voices/`, restarts the `raphael-tts` systemd service, and verifies health via `http://localhost:8880/health`.
3. **Retire legacy services** — stops and disables `raphael-tts` on ThinkPad P53 and `worker-01`.

### Nightly GPT-SoVITS Training

The **`nightly-tts-train.yml`** playbook configures autonomous voice optimization on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`.
- Creates a sudoers rule (`/etc/sudoers.d/raphael-tts-train`) allowing the `maynard` user passwordless control over `gpt-sovits-backend` and `raphael-tts` services only.
- Installs a **`raphael-tts-nightly-train.service`** (type `oneshot`) that runs the optimizer script using the GPT-SoVITS venv at `/opt/gpt-sovits/venv`, with `LD_LIBRARY_PATH` configured for CUDA 12.6 libraries on aarch64.
- Activates a **daily 03:00 AM timer** (`raphael-tts-nightly-train.timer`) to trigger training.

## Deployment & Wiring

### Ports & Endpoints

| Service | Port | Endpoint | Host |
|---|---|---|---|
| Faster-Whisper STT | `8001` | `/v1/audio/transcriptions` | `orin-nano` |
| Kokoro TTS | `8880` | `/v1/audio/speech` | `orin-nano` |
| Kokoro Health | `8880` | `/health` | `orin-nano` |

### Systemd Services

| Unit | Type | Host | Purpose |
|---|---|---|---|
| `raphael-tts` | long-running | `orin-nano` | Kokoro TTS server |
| `raphael-tts` | long-running | `agx-orin` | Legacy Piper TTS |
| `raphael-tts-nightly-train` | oneshot | `orin-nano` | GPT-SoVITS training |
| `raphael-tts-nightly-train.timer` | timer | `orin-nano` | 03:00 daily trigger |
| `gpt-sovits-backend` | long-running | `orin-nano` | GPT-SoVITS inference |

### Key Playbooks

| Playbook | Target |

---
*Curated by Raphael from Git + RAG on 2026-12-18 10:12 PM EST.*
