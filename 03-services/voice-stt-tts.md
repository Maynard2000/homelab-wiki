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

Two lazy-init functions (`get_engine()` and `get_dsp()`) load the Kokoro ONNX session and DSP dictionary on first request. The `apply_raphael_dsp()` function takes raw audio numpy arrays and the sample rate, applies the DSP config, and returns processed audio bytes. The service listens on port **8880** and exposes a `/v1/audio/speech` endpoint, referenced in `config.py` as:

```
TTS_URL = http://{ORIN_NANO_HOST}:8880/v1/audio/speech
```

### STT (Faster-Whisper)

Faster-Whisper runs on `orin-nano` port **8001**, exposing an OpenAI-compatible `/v1/audio/transcriptions` endpoint. The URL is configured in `config.py`:

```
STT_URL = http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions
```

### Legacy Piper TTS

The original Piper-based TTS used `en_US-amy-medium` as its base voice. Two deployment playbooks exist:

- **`deploy_raphael_tts_ubuntu.yml`** — targets Ubuntu nodes (e.g., ThinkPad P53). Installs `onnxruntime-gpu` in a venv at `/opt/piper`, downloads the ONNX model and config, and deploys a `server.py` that runs a `ThreadingHTTPServer` with CUDA execution provider support.
- **`deploy_raphael_tts_alpine.yml`** — targets Alpine-based worker nodes. Uses `apk` packages (`py3-onnxruntime`, `py3-numpy`, `espeak-ng`) for zero-compilation deployment. Includes a reference audio extractor script (`extract_ref.sh`) that pulls a YouTube clip via `yt-dlp`, normalizes it with `ffmpeg` (highpass/lowpass/loudnorm), and saves a clean reference WAV.

### Voice Migration & Fine-Tuning

The `migrate-raphael-voice.yml` playbook handles the full voice lifecycle:

1. **Export** — finds the latest PyTorch Lightning checkpoint on `thinkpad-p53`, exports it to `raphael.onnx` via `piper.train.export_onnx`, and copies the config alongside it.
2. **Deploy** — copies `raphael.onnx` and `raphael.onnx.json` to `agx-orin` at `/opt/raphael-multimodal/tts/voices`, restarts the `raphael-tts` systemd service, and verifies health at `http://localhost:8880/health`.
3. **Retire** — stops and disables legacy `raphael-tts` on `thinkpad-p53` and `worker-01`.

### Nightly GPT-SoVITS Training

The `nightly-tts-train.yml` playbook configures autonomous voice optimization on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage`
- Creates a sudoers rule allowing `maynard` to control `gpt-sovits-backend` and `raphael-tts` services without password
- Installs a **systemd oneshot service** (`raphael-tts-nightly-train.service`) with CUDA library paths configured via `LD_LIBRARY_PATH`
- Activates a **daily timer** at 03:00 AM via `raphael-tts-nightly-train.timer`

## Deployment & Wiring

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8001` | Faster-Whisper STT | HTTP (OpenAI-compat) |
| `8880` | Kokoro TTS / Piper TTS | HTTP |

### Systemd Services

| Unit | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `orin-nano`, `agx-orin` | long-running | manual/boot |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | 03:00 timer |
| `raphael-tts-nightly-train.timer` | `orin-nano` | timer | daily |
| `gpt-sovits-backend` | `orin-nano` | long-running | manual/boot |

### Key Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-kokoro.yml` | `orin-nano` | Deploy Kokoro-82M sidecar |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper TTS (Ubuntu) |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Legacy Piper TTS (Alpine) |
| `migrate-raphael-voice.yml` | multi-host | Export & deploy fine-tuned voice |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS nightly training |
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` | Migrate Kokoro to Orin Nano |

### Environment Variables (config.py)

| Variable | Default | Description

---
*Curated by Raphael from Git + RAG on 2026-12-17 10:01 PM EST.*
