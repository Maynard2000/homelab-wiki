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

- **Model path**: `kokoro-v1.0.onnx` — the quantized Kokoro-82M ONNX graph.
- **Voices path**: `voices-v1.0.bin` — pre-trained voice embeddings.
- **DSP config**: `raphael_dsp.json` — custom post-processing parameters (EQ, normalization, etc.).

The `get_engine()` function instantiates `Kokoro(MODEL_PATH, VOICES_PATH)` on first call; `get_dsp()` loads the JSON config similarly. The `apply_raphael_dsp()` function takes raw numpy audio and sample rate, applies the DSP chain, and returns encoded audio bytes. This lazy pattern keeps cold-start fast and memory lean.

The TTS endpoint is exposed at `TTS_URL` (`http://orin-nano:8880/v1/audio/speech`), following the OpenAI-compatible speech API convention.

### Faster-Whisper STT

Faster-Whisper runs on `orin-nano` port `8001`, exposing `/v1/audio/transcriptions`. It accepts audio input and returns text transcriptions via an OpenAI-compatible API. The URL is configured in `config.py` as:

```python
STT_URL = os.getenv("STT_URL", f"http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions")
```

### Legacy Piper TTS (Historical)

The original TTS pipeline used **Piper** with the `en_US-amy-medium` voice model. Deployment playbooks exist for both Ubuntu (`deploy_raphael_tts_ubuntu.yml`) and Alpine (`deploy_raphael_tts_alpine.yml`) targets:

- **Ubuntu (ThinkPad P53)**: Installed `onnxruntime-gpu` in a venv at `/opt/piper`, downloaded the ONNX model and config, and deployed a `server.py` HTTP server using `CUDAExecutionProvider` with CPU fallback. Phoneme IDs were generated via `espeak-ng --ipa=3`.
- **Alpine (worker-01)**: Used native `py3-onnxruntime` and `espeak-ng` packages via `apk` for zero-compilation deployment.

A reference audio extraction script (`extract_ref.sh`) used `yt-dlp` and `ffmpeg` to pull a clean voice sample from a YouTube clip, applying highpass/lowpass filtering and loudness normalization.

### Voice Fine-Tuning & Migration

The `migrate-raphael-voice.yml` playbook documents the full voice migration:

1. **Export** the latest PyTorch Lightning checkpoint from `thinkpad-p53` to `raphael.onnx` using `piper.train.export_onnx`.
2. **Deploy** the exported model to `agx-orin` at `/opt/raphael-multimodal/tts/voices/`.
3. **Restart** the `raphael-tts` systemd service and verify health at `http://localhost:8880/health`.
4. **Retire** legacy services on `thinkpad-p53` and `worker-01`.

### GPT-SoVITS Nightly Training

The `nightly-tts-train.yml` playbook configures autonomous voice optimization on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`.
- Creates a sudoers rule allowing `maynard` to control `gpt-sovits-backend` and `raphael-tts` services without password.
- Installs a **systemd oneshot service** (`raphael-tts-nightly-train.service`) with CUDA library paths configured for Python 3.10 on aarch64.
- Activates a **daily timer** at 03:00 AM via `raphael-tts-nightly-train.timer`.

## Deployment & Wiring

### Ports & Endpoints

| Service | Port | Endpoint | Host |
|---|---|---|---|
| Faster-Whisper STT | `8001` | `/v1/audio/transcriptions` | `orin-nano` |
| Kokoro TTS | `8880` | `/v1/audio/speech` | `orin-nano` |
| TTS Health Check | `8880` | `/health` | `orin-nano` |

### Systemd Services

| Unit | Type | Host | Trigger |
|---|---|---|---|
| `raphael-tts` | long-running | `orin-nano` | manual/boot |
| `raphael-tts-nightly-train` | oneshot | `orin-nano` | timer 03:00 |
| `raphael-tts-nightly-train.timer` | timer | `orin-nano` | daily |
| `gpt-sovits-backend` | long-running | `orin-nano` | manual/boot |

### Key Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper TTS setup |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Alpine Piper TTS |
| `migrate-raphael-voice.yml` | multi-host | Export & deploy fine-tuned voice |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS nightly training |
| `deploy-orin-kokoro.yml` | `orin-nano` | Kokoro-82M sidecar deploy |

---
*Curated by Raphael from Git + RAG on 2026-12-20 06:38 PM EST.*
