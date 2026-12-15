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

The `get_engine()` and `get_dsp()` functions use a global-singleton pattern: on first call they load the model/config into `_kokoro` and `_dsp`; subsequent calls return the cached instance. The `apply_raphael_dsp()` function takes raw NumPy audio arrays and the sample rate, applies the DSP chain, and returns encoded audio bytes.

The endpoint is exposed at `TTS_URL` (`http://orin-nano:8880/v1/audio/speech`), following the OpenAI TTS API convention.

### Faster-Whisper STT

Faster-Whisper runs on port `8001` on the Orin Nano, exposing `/v1/audio/transcriptions`. It accepts audio input and returns text transcripts via an OpenAI-compatible API. The URL is configured in `config.py` as:

```python
STT_URL = os.getenv("STT_URL", f"http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions")
```

### Legacy Piper TTS

The original Piper deployment used `en_US-amy-medium` as a base voice. Two Ansible playbooks handled deployment:

- **`deploy_raphael_tts_ubuntu.yml`** — targets Ubuntu nodes (ThinkPad P53). Installs `onnxruntime-gpu`, creates a venv at `/opt/piper/venv`, downloads the ONNX model, and deploys a `server.py` that uses `CUDAExecutionProvider` for GPU-accelerated inference. Phonemization is handled by `espeak-ng`.
- **`deploy_raphael_tts_alpine.yml`** — targets Alpine-based worker nodes. Uses `apk` packages (`py3-onnxruntime`, `py3-numpy`, `espeak-ng`) for zero-compilation deployment. Also includes a reference audio extraction script that pulls a clip from YouTube via `yt-dlp` and normalizes it with `ffmpeg` (highpass/lowpass filtering, loudness normalization to −16 LUFS).

### Voice Fine-Tuning & Migration

The `migrate-raphael-voice.yml` playbook orchestrates the full voice migration pipeline:

1. **Export** — finds the latest PyTorch Lightning checkpoint (`.ckpt`) on `thinkpad-p53`, exports it to `raphael.onnx` via `piper.train.export_onnx`
2. **Deploy** — copies the ONNX model + config to `agx-orin` at `/opt/raphael-multimodal/tts/voices/`, restarts the `raphael-tts` systemd service, and verifies health at `http://localhost:8880/health`
3. **Retire** — stops and disables legacy `raphael-tts` services on `thinkpad-p53` and `worker-01`

### GPT-SoVITS Nightly Training

The `nightly-tts-train.yml` playbook configures autonomous voice optimization on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`
- Uses a venv at `/opt/gpt-sovits/venv` with CUDA library paths configured via `LD_LIBRARY_PATH`
- Runs as a **systemd oneshot service** (`raphael-tts-nightly-train.service`) triggered by a daily timer at **03:00 AM**
- Grants `maynard` passwordless `sudo` for `gpt-sovits-backend` and `raphael-tts` service control only (scoped via `/etc/sudoers.d/raphael-tts-train`)

## Deployment & Wiring

### Ports & Endpoints

| Service | Endpoint | Port |
|---|---|---|
| STT (Whisper) | `/v1/audio/transcriptions` | `8001` |
| TTS (Kokoro) | `/v1/audio/speech` | `8880` |
| TTS Health | `/health` | `8880` |

### Systemd Services

| Unit | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `orin-nano` | service | manual/boot |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | 03:00 timer |
| `gpt-sovits-backend` | `orin-nano` | service | manual/boot |

### Key Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_raphael_tts_ubuntu.yml` | Ubuntu nodes | Piper TTS setup |
| `deploy_raphael_tts_alpine.yml` | Alpine workers | Native ONNX TTS |
| `migrate-raphael-voice.yml` | P53 → AGX Orin | Voice export/deploy |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS training |
| `deploy-orin-kokoro.yml` | `orin-nano` | Kokoro sidecar |

### Config.py Integration

All voice endpoints are resolved through environment variables with sensible defaults pointing to `orin-nano.home`:

```python
STT_URL

---
*Curated by Raphael from Git + RAG on 2026-12-15 03:01 PM EST.*
