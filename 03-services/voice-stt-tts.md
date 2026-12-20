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

- **`MODEL_PATH`** — `kokoro-v1.0.onnx` (the quantized model weights)
- **`VOICES_PATH`** — `voices-v1.0.bin` (voice embedding binary)
- **`DSP_PATH`** — `raphael_dsp.json` (custom post-processing config)

The `get_engine()` function instantiates `Kokoro(MODEL_PATH, VOICES_PATH)` on first call. The `get_dsp()` function loads the JSON DSP config. The `apply_raphael_dsp(audio, sr)` function applies the configured signal processing chain to raw audio before encoding it for HTTP response.

The TTS endpoint is exposed at `TTS_URL` (`http://orin-nano:8880/v1/audio/speech`), following the OpenAI-compatible speech API convention.

### STT Service

Faster-Whisper runs on port `8001` on the Orin Nano, configured via `STT_URL` in `config.py`. It accepts audio uploads and returns transcriptions through an OpenAI-compatible `/v1/audio/transcriptions` endpoint.

### Legacy Piper TTS (Historical)

The original Piper deployment used `en_US-amy-medium` as the base voice. Two Ansible playbooks handled deployment:

- **`deploy_raphael_tts_ubuntu.yml`** — targets Ubuntu nodes (e.g., `thinkpad-p53`); installs `onnxruntime-gpu`, `espeak-ng`, `ffmpeg`, and deploys a `ThreadingHTTPServer`-based Python TTS server at `/opt/piper/server.py` using CUDA execution provider.
- **`deploy_raphael_tts_alpine.yml`** — targets Alpine-based worker nodes; installs native `py3-onnxruntime` and `espeak-ng` via `apk` for zero-compilation deployment.

Both playbooks download the ONNX model and JSON config from HuggingFace using base64-encoded URLs to prevent clipboard/terminal path stripping.

### Voice Fine-Tuning & Migration

The **`migrate-raphael-voice.yml`** playbook orchestrates the full voice migration pipeline:

1. **Export** — finds the latest PyTorch Lightning `.ckpt` on `thinkpad-p53`, exports it to `raphael.onnx` via `piper.train.export_onnx`
2. **Deploy** — copies `raphael.onnx` + `raphael.onnx.json` to `agx-orin` at `/opt/raphael-multimodal/tts/voices/`
3. **Restart** — restarts `raphael-tts` systemd service on `agx-orin`, verifies health at `http://localhost:8880/health`
4. **Retire** — stops and disables legacy `raphael-tts` on `worker-01`

### Nightly GPT-SoVITS Training

The **`nightly-tts-train.yml`** playbook configures autonomous voice optimization on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`
- Creates a systemd oneshot service (`raphael-tts-nightly-train.service`) with CUDA library paths configured for the GPT-SoVITS venv
- Grants `maynard` passwordless `systemctl` access to `gpt-sovits-backend` and `raphael-tts` services via `/etc/sudoers.d/raphael-tts-train`
- Activates a daily timer at **03:00 AM** via `raphael-tts-nightly-train.timer`

## Deployment & Wiring

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8001` | Faster-Whisper STT | HTTP |
| `8880` | Kokoro TTS / Piper TTS | HTTP |

### Key Paths

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/tts/` | Kokoro TTS sidecar root |
| `/opt/piper/` | Legacy Piper server + venv |
| `/opt/raphael-tts/` | TTS scripts, refs, output |
| `/opt/gpt-sovits/venv/` | GPT-SoVITS Python venv |
| `/opt/raphael-tts-dataset/train_sage/` | Nightly training scripts |

### Systemd Services

| Unit | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `agx-orin` | long-running | manual/restart |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | 03:00 timer |
| `gpt-sovits-backend` | `orin-nano` | long-running | manual/restart |

### Environment Variables (config.py)

```
STT_URL = http://orin-nano:8001/v1/audio/transcriptions
TTS_URL = http://orin-nano:8880/v1/audio/speech
```

Both resolve via `ORIN_NANO_HOST` (default: `orin-nano.home`).

### Ansible Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper deploy |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Alpine Piper deploy |
| `migrate-raphael

---
*Curated by Raphael from Git + RAG on 2026-12-20 04:24 PM EST.*
