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

- **`MODEL_PATH`** — `kokoro-v1.0.onnx` (the quantized Kokoro-82M model)
- **`VOICES_PATH`** — `voices-v1.0.bin` (voice embedding binary)
- **`DSP_PATH`** — `raphael_dsp.json` (custom post-processing config)

The `get_engine()` function instantiates `Kokoro(MODEL_PATH, VOICES_PATH)` on first call. The `get_dsp()` function loads the JSON DSP config. The `apply_raphael_dsp(audio, sr)` function applies the configured signal-chain processing to raw audio before encoding. The endpoint is exposed at `TTS_URL` (`http://orin-nano:8880/v1/audio/speech`).

### STT Endpoint

Configured via `config.py`:

```python
STT_URL = os.getenv("STT_URL",
    f"http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions")
```

This exposes an OpenAI-compatible `/v1/audio/transcriptions` endpoint powered by Faster-Whisper, accepting audio uploads and returning transcribed text.

### Legacy Piper TTS (Historical)

Two Ansible playbooks deployed Piper-based TTS across the fleet:

- **`deploy_raphael_tts_ubuntu.yml`** — targets Ubuntu nodes (e.g., ThinkPad P53). Installs `onnxruntime-gpu` in a venv at `/opt/piper`, downloads `en_US-amy-medium.onnx`, and deploys a `server.py` that runs an ONNX inference session with `CUDAExecutionProvider`. Uses `espeak-ng` for phoneme ID mapping.
- **`deploy_raphael_tts_alpine.yml`** — targets Alpine-based worker nodes. Uses `py3-onnxruntime` via `apk` (zero C++ compilation), deploys to `/opt/raphael-tts`.

Both create the directory structure under `/opt/raphael-tts` with subdirectories for `models`, `refs`, `output`, and `scripts`.

### Voice Fine-Tuning & Migration

The **`migrate-raphael-voice.yml`** playbook handles the full voice migration pipeline:

1. **Export** — finds the newest PyTorch Lightning `.ckpt` on `thinkpad-p53`, exports it to `raphael.onnx` via `piper.train.export_onnx`
2. **Deploy** — copies `raphael.onnx` + `raphael.onnx.json` to `agx-orin` at `/opt/raphael-multimodal/tts/voices/`
3. **Restart** — restarts `raphael-tts` on `agx-orin`, verifies health at `http://localhost:8880/health`
4. **Retire** — stops and disables legacy `raphael-tts` on `worker-01`

### Nightly GPT-SoVITS Training

The **`nightly-tts-train.yml`** playbook configures autonomous voice optimization on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`
- Creates a sudoers rule allowing `maynard` to control `gpt-sovits-backend` and `raphael-tts` services without password
- Installs a **systemd oneshot service** (`raphael-tts-nightly-train.service`) with CUDA library paths configured for the ARM aarch64 environment
- Activates a **daily timer** at 03:00 AM via `raphael-tts-nightly-train.timer`

## Deployment & Wiring

### Port Map

| Service | Port | Protocol | Host |
|---|---|---|---|
| Faster-Whisper STT | `8001` | HTTP | `orin-nano` |
| Kokoro TTS | `8880` | HTTP | `orin-nano` |
| Legacy Piper TTS | `8880` | HTTP | `agx-orin` |

### Systemd Units

| Unit | Type | Host | Trigger |
|---|---|---|---|
| `raphael-tts` | service | `agx-orin` | manual/restart |
| `raphael-tts-nightly-train` | oneshot | `orin-nano` | timer 03:00 |
| `raphael-tts-nightly-train.timer` | timer | `orin-nano` | daily |

### Key Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-kokoro.yml` | `orin-nano` | Deploy Kokoro sidecar |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper on Ubuntu |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Legacy Piper on Alpine |
| `migrate-raphael-voice.yml` | multi-host | Export & deploy custom voice |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS nightly training |

### Environment Variables

All voice endpoints are configured in `config.py` and overridable via `.env`:

- **`STT_URL`** — defaults to `http://orin-nano.home:8001/v1/audio/transcriptions`
- **`TTS_URL`** — defaults to `http://orin-nano.home:8880/v1/audio/speech`

Both

---
*Curated by Raphael from Git + RAG on 2026-12-20 11:08 AM EST.*
