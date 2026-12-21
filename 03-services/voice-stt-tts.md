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

- **Model path**: `kokoro-v1.0.onnx` — the quantized Kokoro-82M ONNX graph
- **Voices path**: `voices-v1.0.bin` — pre-trained voice embeddings
- **DSP config**: `raphael_dsp.json` — custom post-processing (EQ, normalization, etc.)

The `get_engine()` and `get_dsp()` functions use a singleton pattern: on first call they load the model/config into module-level globals (`_kokoro`, `_dsp`), then return the cached instance on subsequent requests. The `apply_raphael_dsp()` function takes raw numpy audio arrays and the sample rate, applies the DSP chain, and returns encoded audio bytes.

The endpoint is wired in `config.py` as:

```
TTS_URL = http://{ORIN_NANO_HOST}:8880/v1/audio/speech
```

### Faster-Whisper STT

Faster-Whisper runs on port `8001` on the Orin Nano, exposing an OpenAI-compatible `/v1/audio/transcriptions` endpoint. The URL is configured as:

```
STT_URL = http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions
```

### Legacy Piper TTS (Historical)

The original Piper deployment used `en_US-amy-medium` as the base voice. Two Ansible playbooks handled deployment:

- **`deploy_raphael_tts_ubuntu.yml`** — targets Ubuntu nodes (e.g., ThinkPad P53). Installs `onnxruntime-gpu`, creates a Python venv at `/opt/piper/venv`, downloads the ONNX model and JSON config, and deploys a `server.py` that uses `CUDAExecutionProvider` for GPU-accelerated inference. Phonemization is handled by `espeak-ng`.
- **`deploy_raphael_tts_alpine.yml`** — targets Alpine-based worker nodes. Uses `apk` packages (`py3-onnxruntime`, `py3-numpy`, `espeak-ng`) for zero-compilation deployment. Also includes a reference audio extraction script (`extract_ref.sh`) that pulls a specific YouTube clip, applies highpass/lowpass filtering and loudness normalization via `ffmpeg`, and saves a clean reference WAV.

### Voice Fine-Tuning & Migration

The `migrate-raphael-voice.yml` playbook handles the full voice lifecycle:

1. **Export on ThinkPad P53**: Finds the latest PyTorch Lightning `.ckpt` checkpoint, exports it to `raphael.onnx` via `piper.train.export_onnx`, and copies the config alongside it.
2. **Deploy to AGX Orin**: Copies `raphael.onnx` and `raphael.onnx.json` to `/opt/raphael-multimodal/tts/voices/`, restarts the `raphael-tts` systemd service, and verifies health at `http://localhost:8880/health`.
3. **Retire legacy**: Stops and disables `raphael-tts` on both ThinkPad P53 and worker-01.

### Nightly GPT-SoVITS Training

The `nightly-tts-train.yml` playbook configures autonomous voice optimization on the Orin Nano:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`
- Creates a sudoers rule allowing `maynard` to start/stop/restart `gpt-sovits-backend` and `raphael-tts` without a password
- Installs a `raphael-tts-nightly-train` systemd oneshot service with CUDA library paths configured for the ARM aarch64 environment
- Activates a daily timer at **03:00 AM**

## Deployment & Wiring

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8001` | Faster-Whisper STT | HTTP (OpenAI-compat) |
| `8880` | Kokoro TTS / Piper TTS | HTTP (OpenAI-compat) |

### Systemd Services

| Unit | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `orin-nano` | long-running | Manual/boot |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | Timer (03:00) |
| `gpt-sovits-backend` | `orin-nano` | long-running | Manual/boot |

### Key Ansible Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_raphael_tts_ubuntu.yml` | ThinkPad P53 | Legacy Piper setup |
| `deploy_raphael_tts_alpine.yml` | Worker nodes | Alpine Piper setup |
| `migrate-raphael-voice.yml` | P53 → AGX Orin | Voice export & deploy |
| `nightly-tts-train.yml` | Orin Nano | GPT-SoVITS nightly |
| `deploy-orin-kokoro.yml` | Orin Nano | Kokoro-82M sidecar |

### Environment Variables (from `config.py`)

- `STT_URL` — defaults to `http://orin-nano.home:8001/v1/audio/transcriptions`
- `TTS_URL` — defaults to `http://orin-nano.home:8880/v1/audio/speech`

Both resolve via the `ORIN_NANO_HOST` env var (default: `orin-nano.home`), keeping the pipeline portable if the

---
*Curated by Raphael from Git + RAG on 2026-12-20 11:56 PM EST.*
