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
- **`apply_raphael_dsp(audio, sr)`** — post-processes raw NumPy audio arrays through the DSP config before encoding to bytes.

Model paths are templated via Ansible variables (`{{ kokoro_dir }}`) and resolve to `/opt/raphael-multimodal/tts/`.

### STT Endpoint

Configured in `config.py` as:

```
STT_URL = http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions
TTS_URL = http://{ORIN_NANO_HOST}:8880/v1/audio/speech
```

Both default to `orin-nano.home` and are overridable via `.env`.

### Legacy Piper Pipeline

The original Piper deployment used two Ansible playbooks:

- **`deploy_raphael_tts_ubuntu.yml`** — targets `thinkpad-p53`, installs `onnxruntime-gpu` in a venv at `/opt/piper`, downloads `en_US-amy-medium.onnx`, and deploys a `ThreadingHTTPServer`-based `server.py` that runs espeak-ng phonemization → ONNX inference with CUDA.
- **`deploy_raphael_tts_alpine.yml`** — targets Alpine-based worker nodes (`worker-01`), installs native `py3-onnxruntime` and `espeak-ng` via `apk`, deploys a synthesis wrapper at `/opt/raphael-tts/scripts/raphael_speak.py`.

### Voice Fine-Tuning & Migration

The **`migrate-raphael-voice.yml`** playbook orchestrates the full voice lifecycle:

1. Finds the latest PyTorch Lightning `.ckpt` on `thinkpad-p53`.
2. Exports it to `raphael.onnx` via `piper.train.export_onnx`.
3. Fetches the ONNX artifacts to `ai-master` staging (`/tmp/raphael-voice/`).
4. Copies them to `agx-orin` at `/opt/raphael-multimodal/tts/voices/`.
5. Restarts `raphael-tts` on `agx-orin` and verifies health at `http://localhost:8880/health`.
6. Stops and disables legacy `raphael-tts` on `thinkpad-p53` and `worker-01`.

### Nightly GPT-SoVITS Training

The **`nightly-tts-train.yml`** playbook configures autonomous voice optimization on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`.
- Creates a sudoers drop-in (`/etc/sudoers.d/raphael-tts-train`) granting `maynard` passwordless control over `gpt-sovits-backend` and `raphael-tts` services only.
- Installs a `oneshot` systemd service (`raphael-tts-nightly-train.service`) with CUDA library paths pointing to the GPT-SoVITS venv at `/opt/gpt-sovits/venv`.
- Activates a daily timer at **03:00 AM** (`raphael-tts-nightly-train.timer`).

## Deployment & Wiring

### Ports & Endpoints

| Port | Service | Protocol |
|---|---|---|
| `8001` | Faster-Whisper STT | HTTP (OpenAI-compat) |
| `8880` | Kokoro / Piper TTS | HTTP |

### Systemd Units

| Unit | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `agx-orin` | service | manual/restart |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | timer (03:00) |
| `gpt-sovits-backend` | `orin-nano` | service | managed by optimizer |

### Key Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-kokoro.yml` | `orin-nano` | Deploy Kokoro sidecar |
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` | Migrate Kokoro templates |
| `migrate-raphael-voice.yml` | multi-host | Export & deploy fine-tuned voice |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS nightly training |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper (Ubuntu) |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Legacy Piper (Alpine) |

### Environment Variables

All voice endpoints are driven by `config.py` and overridable via `.env`:

- `STT_URL` — Faster-Whisper transcription endpoint.
- `TTS_URL` — TTS speech synthesis endpoint.
- `ORIN_NANO_HOST` — defaults to `orin-nano.home`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **STT** | Speech-to-Text — converting spoken audio into

---
*Curated by Raphael from Git + RAG on 2026-12-19 03:49 AM EST.*
