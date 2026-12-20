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

- **`MODEL_PATH`** — `/opt/raphael-multimodal/tts/kokoro-v1.0.onnx`
- **`VOICES_PATH`** — `/opt/raphael-multimodal/tts/voices-v1.0.bin`
- **`DSP_PATH`** — `/opt/raphael-multimodal/tts/raphael_dsp.json`

On first request, `get_engine()` instantiates `Kokoro(MODEL_PATH, VOICES_PATH)` and `get_dsp()` loads the JSON DSP config. The `apply_raphael_dsp()` function post-processes raw audio arrays before encoding to bytes. The endpoint is exposed at `TTS_URL` (`http://orin-nano:8880/v1/audio/speech`), matching the OpenAI TTS API shape.

### STT Endpoint

`STT_URL` resolves to `http://orin-nano:8001/v1/audio/transcriptions`. This is a Faster-Whisper server providing OpenAI-compatible audio transcription. No custom DSP or post-processing is applied—raw transcription text is returned.

### Legacy Piper TTS (Superseded)

The original Piper deployment used `en_US-amy-medium` as the base voice. Two Ansible playbooks handled deployment:

- **`deploy_raphael_tts_ubuntu.yml`** — targets Ubuntu nodes (e.g., `thinkpad-p53`). Installs `onnxruntime-gpu`, `espeak-ng`, and `ffmpeg` via apt. Creates a Python venv at `/opt/piper/venv`, downloads the ONNX model to `/opt/piper/voices/`, and deploys a `server.py` that uses `CUDAExecutionProvider` for GPU-accelerated inference.
- **`deploy_raphael_tts_alpine.yml`** — targets Alpine-based worker nodes (e.g., `worker-01`). Uses `apk` for native packages (`py3-onnxruntime`, `py3-numpy`, `espeak-ng`) with zero C++ compilation. Deploys to `/opt/raphael-tts/`.

Both playbooks also deploy a reference audio extraction script (`extract_ref.sh`) that pulls a YouTube clip via `yt-dlp`, applies highpass/lowpass filtering and loudness normalization via `ffmpeg`, and saves a clean reference WAV for voice cloning.

### Voice Fine-Tuning & Migration

The `migrate-raphael-voice.yml` playbook orchestrates the full voice migration pipeline:

1. **Export** — finds the latest PyTorch Lightning `.ckpt` on `thinkpad-p53`, exports it to `raphael.onnx` via `piper.train.export_onnx`, and fetches the artifacts to the control node.
2. **Deploy** — copies `raphael.onnx` and `raphael.onnx.json` to `agx-orin` at `/opt/raphael-multimodal/tts/voices/`, restarts the `raphael-tts` systemd service, and verifies health at `http://localhost:8880/health`.
3. **Retire** — stops and disables legacy `raphael-tts` on `thinkpad-p53` and `worker-01`.

### Nightly GPT-SoVITS Training

The `nightly-tts-train.yml` playbook configures autonomous voice optimization on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`.
- Creates a systemd oneshot service (`raphael-tts-nightly-train.service`) with `LD_LIBRARY_PATH` pointing to CUDA 12.6 libraries for aarch64.
- Grants `maynard` passwordless sudo for `gpt-sovits-backend` and `raphael-tts` service control via `/etc/sudoers.d/raphael-tts-train`.
- Activates a daily timer at **03:00 AM** (`raphael-tts-nightly-train.timer`).

## Deployment & Wiring

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8001` | Faster-Whisper STT | HTTP (OpenAI-compat) |
| `8880` | Kokoro TTS / Piper TTS | HTTP (OpenAI-compat) |

### Systemd Services

| Unit | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `orin-nano`, `agx-orin` | long-running | Manual / boot |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | Timer (03:00) |
| `gpt-sovits-backend` | `orin-nano` | long-running | Manual / boot |

### Key Environment Variables (from `config.py`)

| Variable | Default |
|---|---|
| `STT_URL` | `http://orin-nano:8001/v1/audio/transcriptions` |
| `TTS_URL` | `http://orin-nano:8880/v1/audio/speech` |

### Ansible Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper TTS + venv |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Legacy Piper TTS (Alpine) |
| `migrate-raphael-voice.yml` | P53 → AGX Orin

---
*Curated by Raphael from Git + RAG on 2026-12-20 04:21 AM EST.*
