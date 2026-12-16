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

- **`_kokoro`** — instantiated on first request via `Kokoro(MODEL_PATH, VOICES_PATH)`.
- **`_dsp`** — loaded from `raphael_dsp.json` on first request.
- **`apply_raphael_dsp(audio, sr)`** — post-processes raw NumPy audio arrays through the DSP config before encoding to bytes.

Model artifacts are templated by Ansible (`{{ kokoro_dir }}`) and resolved at deploy time:

| File | Purpose |
|---|---|
| `kokoro-v1.0.onnx` | Quantized Kokoro-82M model |
| `voices-v1.0.bin` | Voice embedding binary |
| `raphael_dsp.json` | Custom DSP post-processing |

The endpoint is exposed at `TTS_URL` (`http://orin-nano:8880/v1/audio/speech`), configured in `config.py`.

### STT — Faster-Whisper

Faster-Whisper runs on `orin-nano:8001` and exposes an OpenAI-compatible `/v1/audio/transcriptions` endpoint. The URL is set via `STT_URL` in `config.py`, defaulting to `http://orin-nano.home:8001/v1/audio/transcriptions`.

### Legacy Piper TTS

The original Piper deployment used `en_US-amy-medium` ONNX models served via a `ThreadingHTTPServer` on Ubuntu nodes. The server (`/opt/piper/server.py`) loaded the model with `CUDAExecutionProvider`, used `espeak-ng` for phoneme ID mapping, and synthesized audio via ONNX Runtime inference. Two Ansible playbooks handled deployment:

- **`deploy_raphael_tts_ubuntu.yml`** — targets Ubuntu nodes (default: `thinkpad-p53`), installs `onnxruntime-gpu` in a venv at `/opt/piper`, downloads voice models, and deploys the HTTP server.
- **`deploy_raphael_tts_alpine.yml`** — targets Alpine-based worker nodes (default: `worker-01`), uses `apk` for native packages (`py3-onnxruntime`, `espeak-ng`), and deploys a synthesis wrapper script.

### Voice Fine-Tuning & Migration

The `migrate-raphael-voice.yml` playbook orchestrates the full voice pipeline:

1. **Export** — finds the latest PyTorch Lightning `.ckpt` on `thinkpad-p53`, exports it to `raphael.onnx` via `piper.train.export_onnx`.
2. **Deploy** — copies the ONNX model + config to `agx-orin:/opt/raphael-multimodal/tts/voices/`, restarts `raphael-tts`, and verifies health at `localhost:8880/health`.
3. **Retire** — stops and disables legacy `raphael-tts` on `worker-01`.

### Nightly GPT-SoVITS Training

The `nightly-tts-train.yml` playbook configures autonomous voice optimization on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`.
- Creates a `Type=oneshot` systemd service (`raphael-tts-nightly-train.service`) running under user `maynard` with CUDA library paths set via `LD_LIBRARY_PATH`.
- Grants passwordless `systemctl` for `gpt-sovits-backend` and `raphael-tts` only (via `/etc/sudoers.d/raphael-tts-train`).
- Activates a daily **03:00 AM timer** (`raphael-tts-nightly-train.timer`).

## Deployment & Wiring

### Ports & Endpoints

| Service | Port | Endpoint |
|---|---|---|
| Faster-Whisper (STT) | `8001` | `/v1/audio/transcriptions` |
| Kokoro TTS | `8880` | `/v1/audio/speech` |
| Kokoro health | `8880` | `/health` |

All three resolve through `config.py` environment variables (`STT_URL`, `TTS_URL`), defaulting to `orin-nano.home`.

### Systemd Services

| Unit | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `orin-nano` | long-running | Manual / boot |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | 03:00 timer |
| `gpt-sovits-backend` | `orin-nano` | long-running | Managed by optimizer |

### Ansible Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper + venv |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Legacy Piper native |
| `migrate-raphael-voice.yml` | P53 → AGX Orin | Export & deploy voice |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS nightly |
| `deploy-orin-kokoro.yml` | `orin-nano` | Kokoro-82M sidecar |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **

---
*Curated by Raphael from Git + RAG on 2026-12-16 12:59 AM EST.*
