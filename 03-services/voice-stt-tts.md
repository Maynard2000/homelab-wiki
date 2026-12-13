# Service Deep-Dive: Speech-to-Text (STT) & Text-to-Speech (TTS)

## Purpose & Architecture

The homelab's voice pipeline gives Raphael the ability to **listen** (STT) and **speak** (TTS). Both capabilities run on the Orin Nano (`orin-nano` / `192.168.1.116`), which has the CUDA-accelerated ARM GPU needed for real-time inference. The architecture spans three TTS engines that have evolved over time, plus a single STT service:

| Service | Engine | Port | Host |
|---|---|---|---|
| STT | Faster-Whisper | `8001` | `orin-nano` (`192.168.1.116`) |
| TTS (primary) | Kokoro-82M ONNX | `8880` | `orin-nano` (`192.168.1.116`) |
| TTS (legacy) | Piper ONNX | `8880` | `agx-orin` |
| TTS (training) | GPT-SoVITS | — | `orin-nano` (`192.168.1.116`) |

The **Kokoro-82M** sidecar is the current production TTS engine. It's a FastAPI app that loads a quantized ONNX model (`kokoro-v1.0.onnx`) with a voices binary (`voices-v1.0.bin`) and applies custom DSP post-processing via `raphael_dsp.json` before returning audio bytes. The engine and DSP config are lazily loaded on first request to minimize startup time.

**Faster-Whisper** handles STT at `STT_URL` (`http://orin-nano:8001/v1/audio/transcriptions`), exposing an OpenAI-compatible transcription endpoint.

The **voice evolution** tells the story: the lab started with **Piper** (a lightweight ONNX TTS using `en_US-amy-medium`), fine-tuned a custom "Raphael" voice via PyTorch Lightning on the ThinkPad P53, exported it to ONNX, and deployed it to the AGX Orin. That legacy service has since been superseded by Kokoro-82M on the Orin Nano, with **GPT-SoVITS** running nightly autonomous training to further refine voice quality.

## Configuration & Components

### Kokoro TTS Sidecar (Primary)

The Kokoro server lives at `/opt/raphael-multimodal/tts/` on `orin-nano`. Key files:

| File | Purpose |
|---|---|
| `kokoro-v1.0.onnx` | Quantized Kokoro-82M model |
| `voices-v1.0.bin` | Voice embeddings binary |
| `raphael_dsp.json` | Custom DSP post-processing config |

The FastAPI app uses two lazy-loaded globals (`_kokoro`, `_dsp`). On first request, `get_engine()` instantiates `Kokoro(MODEL_PATH, VOICES_PATH)` and `get_dsp()` parses the JSON config. The `apply_raphael_dsp()` function takes raw NumPy audio arrays and the sample rate, applies the DSP chain from the config, and returns encoded audio bytes. The endpoint is exposed at `TTS_URL` (`http://orin-nano:8880/v1/audio/speech`), compatible with the OpenAI speech API shape.

### Faster-Whisper STT

Faster-Whisper runs on `orin-nano` port `8001`, exposing `/v1/audio/transcriptions`. The URL is configured in `config.py` as:

```python
STT_URL = os.getenv("STT_URL", f"http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions")
```

This follows the OpenAI-compatible API, so any client that speaks the OpenAI audio API can transcribe audio by POSTing to this endpoint.

### Legacy Piper TTS

Two Ansible playbooks deployed Piper-based TTS:

- **`deploy_raphael_tts_ubuntu.yml`** — targets Ubuntu nodes (default `thinkpad-p53`). Installs `onnxruntime-gpu`, downloads `en_US-amy-medium.onnx` + `.json` from HuggingFace, creates a Python venv at `/opt/piper/venv`, and deploys a `ThreadingHTTPServer`-based TTS server at `/opt/piper/server.py`. The server uses `espeak-ng` for phoneme ID mapping and runs inference via `CUDAExecutionProvider` with CPU fallback.

- **`deploy_raphael_tts_alpine.yml`** — targets Alpine-based worker nodes (default `worker-01`). Uses `apk` packages (`py3-onnxruntime`, `py3-numpy`, `espeak-ng`) for zero-compilation deployment. Creates the same directory structure under `/opt/raphael-tts/` and deploys a reference audio extraction script (`extract_ref.sh`) that pulls a clip from YouTube via `yt-dlp`, applies highpass/lowpass filtering and loudness normalization via `ffmpeg`, and saves a clean reference WAV.

### Fine-Tuned Voice Migration

The **`migrate-raphael-voice.yml`** playbook handles the full voice migration pipeline:

1. **Export on `thinkpad-p53`**: Finds the latest PyTorch Lightning `.ckpt` checkpoint, exports it to `raphael.onnx` via `piper.train.export_onnx`, copies the config JSON alongside it, and fetches both files to `ai-master` staging at `/tmp/raphael-voice/`.
2. **Deploy to `agx-orin`**: Copies `raphael.onnx` and `raphael.onnx.json` to `/opt/raphael-multimodal/tts/voices/`, restarts the `raphael-tts` systemd service, and verifies health via `http://localhost:8880/health`.
3. **Retire legacy**: Stops and disables `raphael-tts` on `thinkpad-p53` and `worker-01`.

### GPT-SoVITS Nightly Training

The **`nightly-tts-train.yml`** playbook configures autonomous voice optimization on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`.
- Creates a sudoers rule (`/etc/sudoers.d/raphael-tts-train`) allowing user `maynard` to start/stop/restart `gpt-sovits-backend` and `raphael-tts` without a password.
- Installs a **systemd oneshot service** (`raphael-tts-nightly-train.service`) with `LD_LIBRARY_PATH` configured for CUDA 12.6 libraries on aarch64.
- Activates a **daily timer** at 03:00 AM via `raphael-tts-nightly-train.timer`.

## Deployment & Wiring

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8001` | Faster-Whisper STT | HTTP (OpenAI-compat) |
| `8880` | Kokoro / Piper TTS | HTTP (OpenAI-compat) |

### Systemd Services

| Unit | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `orin-nano`, `agx-orin` | long-running | Manual / restart |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | Timer (03:00 daily) |
| `gpt-sovits-backend` | `orin-nano` | long-running | Managed by optimizer |

### Ansible Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper TTS setup |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Alpine Piper T

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 06:31 AM EST.*
