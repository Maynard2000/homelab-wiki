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

Model paths are templated via Ansible (`{{ kokoro_dir }}`), resolved at deploy time by `deploy-orin-kokoro.yml`.

### STT Endpoint

Configured in `config.py`:

```
STT_URL = http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions
TTS_URL = http://{ORIN_NANO_HOST}:8880/v1/audio/speech
```

Both resolve to `orin-nano.home` by default. Raphael's runner calls these URLs for voice input/output during conversations.

### Legacy Piper Pipeline

Two Ansible playbooks handle the original Piper deployment:

| Playbook | Target | Key Details |
|---|---|---|
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | venv + `onnxruntime-gpu`, HTTP server on `:8880` |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | native `apk` packages, zero C++ compilation |

Both download `en_US-amy-medium.onnx` + `.json` from HuggingFace (base64-encoded URLs to prevent clipboard stripping). The Ubuntu variant creates a `ThreadingHTTPServer` that runs ONNX inference with `CUDAExecutionProvider` and uses `espeak-ng` for phoneme ID mapping. The Alpine variant uses `py3-onnxruntime` system packages instead.

### Voice Fine-Tuning & Migration

The `migrate-raphael-voice.yml` playbook orchestrates a three-host pipeline:

1. **thinkpad-p53** — finds the latest PyTorch Lightning `.ckpt` (excluding the base `amy-medium-base.ckpt`), exports it to `raphael.onnx` via `piper.train.export_onnx`, and fetches artifacts to `ai-master` staging at `/tmp/raphael-voice/`.
2. **agx-orin** — copies `raphael.onnx` + `raphael.onnx.json` into `/opt/raphael-multimodal/tts/voices/`, restarts `raphael-tts`, and verifies health at `http://localhost:8880/health`.
3. **worker-01** — stops and disables the legacy `raphael-tts` systemd service (cleanup).

### GPT-SoVITS Nightly Training

The `nightly-tts-train.yml` playbook configures autonomous voice optimization on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`.
- Creates a sudoers rule (`/etc/sudoers.d/raphael-tts-train`) allowing `maynard` to start/stop/restart `gpt-sovits-backend` and `raphael-tts` without a password.
- Installs a `oneshot` systemd service (`raphael-tts-nightly-train.service`) with CUDA library paths pointing to the GPT-SoVITS venv and CUDA 12.6.
- Activates a daily timer at **03:00 AM** via `raphael-tts-nightly-train.timer`.

## Deployment & Wiring

### Ports & Endpoints

| Port | Service | Protocol |
|---|---|---|
| `8001` | Faster-Whisper STT | HTTP (OpenAI-compat) |
| `8880` | Kokoro TTS / Piper TTS | HTTP |

### Systemd Services

| Unit | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `orin-nano`, `agx-orin` | long-running | manual/restart |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | timer (03:00) |
| `gpt-sovits-backend` | `orin-nano` | long-running | manual/restart |

### Key Playbooks

| Playbook | Purpose |
|---|---|
| `deploy-orin-kokoro.yml` | Deploy Kokoro-82M sidecar to Orin Nano |
| `deploy_raphael_tts_ubuntu.yml` | Legacy Piper TTS on Ubuntu (P53) |
| `deploy_raphael_tts_alpine.yml` | Legacy Piper TTS on Alpine (worker-01) |
| `migrate-raphael-voice.yml` | Export fine-tuned voice, deploy to AGX Orin |
| `nightly-tts-train.yml` | GPT-SoVITS nightly training on Orin Nano |
| `migrate-tier0-to-orin-nano.yml` | Consolidate services to Orin Nano |

### Environment Variables

All voice endpoints are driven by `config.py` environment variables with sensible defaults:

- `ORIN_NANO_HOST` — defaults to `orin-nano.home`
- `STT_URL` — derived from `ORIN_NANO_HOST` + port `8001`
- `TTS_URL` — derived from `ORIN_NANO_HOST` + port `8880`

Override via `.env

---
*Curated by Raphael from Git + RAG on 2026-12-16 06:15 AM EST.*
