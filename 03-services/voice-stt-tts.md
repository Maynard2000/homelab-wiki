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
- **`get_dsp()`** — reads `raphael_dsp.json` once, caching in `_dsp`.
- **`apply_raphael_dsp(audio, sr)`** — applies the DSP configuration (EQ, normalization, etc.) to the raw numpy audio array before encoding to bytes.

Model paths are templated via Ansible (`{{ kokoro_dir }}`) and resolve to `/opt/raphael-multimodal/tts/`. The service listens on port **8880** and exposes a `/v1/audio/speech` endpoint, matching the `TTS_URL` in `config.py`.

### STT — Faster-Whisper

Faster-Whisper runs on `orin-nano` port **8001**, exposing `/v1/audio/transcriptions`. The URL is configured via `STT_URL` in `config.py`, defaulting to `http://orin-nano.home:8001/v1/audio/transcriptions`.

### Legacy Piper TTS

The original Piper deployment used `en_US-amy-medium` ONNX voice models served via a `ThreadingHTTPServer` on Ubuntu nodes. The server (`/opt/piper/server.py`) loaded the model with `CUDAExecutionProvider`, used `espeak-ng` for phoneme ID mapping, and synthesized audio via ONNX Runtime inference. This was deployed via `deploy_raphael_tts_ubuntu.yml` to the ThinkPad P53 and later migrated to `agx-orin`.

### GPT-SoVITS Nightly Training

The `nightly-tts-train.yml` playbook deploys an autonomous voice optimizer to `orin-nano`:

- **Script**: `/opt/raphael-tts-dataset/train_sage/autonomous_voice_optimizer.py`
- **Virtualenv**: `/opt/gpt-sovits/venv`
- **Systemd service**: `raphael-tts-nightly-train.service` (type `oneshot`)
- **Timer**: `raphael-tts-nightly-train.timer` — fires daily at **03:00 AM**
- **Sudoers**: `maynard` gets passwordless `systemctl` control for `gpt-sovits-backend` and `raphael-tts` only

The service sets `LD_LIBRARY_PATH` to include CUDA 12.6 libraries for aarch64, ensuring GPU-accelerated training on the Orin Nano's ARM architecture.

## Deployment & Wiring

### Key Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper TTS server |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Native Alpine Piper TTS |
| `migrate-raphael-voice.yml` | `thinkpad-p53` → `agx-orin` | Export & deploy fine-tuned voice |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS nightly training |
| `deploy-orin-kokoro.yml` | `orin-nano` | Kokoro-82M sidecar |

### Voice Migration Flow

The `migrate-raphael-voice.yml` playbook executes a three-host pipeline:

1. **thinkpad-p53**: Finds the latest PyTorch Lightning `.ckpt` checkpoint, exports it to `raphael.onnx` via `piper.train.export_onnx`, and fetches the artifacts to `/tmp/raphael-voice/` on the control node.
2. **agx-orin**: Copies `raphael.onnx` + `raphael.onnx.json` to `/opt/raphael-multimodal/tts/voices/`, restarts `raphael-tts`, and verifies health at `http://localhost:8880/health`.
3. **worker-01**: Stops and disables the legacy `raphael-tts` service (cleanup).

### Port Summary

| Port | Service | Protocol |
|---|---|---|
| `8001` | Faster-Whisper STT | HTTP (OpenAI-compat) |
| `8880` | Kokoro / Piper TTS | HTTP (OpenAI-compat) |

### Systemd Units

- **`raphael-tts`** — the TTS inference server (Kokoro or legacy Piper), managed on `orin-nano` and `agx-orin`.
- **`raphael-tts-nightly-train.service`** — oneshot training job on `orin-nano`, triggered by `raphael-tts-nightly-train.timer` at 03:00 daily.
- **`gpt-sovits-backend`** — the GPT-SoVITS backend service, controllable via sudoers rules for the training pipeline.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **STT** | Speech-to-Text — converting audio input into written text transcription. |
| **TTS** | Text-to-Speech — synthesizing natural-sounding audio from written text. |
| **ONNX** | Open Neural Network Exchange — an open format for representing ML models, enabling cross-platform inference without framework dependencies. |
| **DSP** | Digital Signal Processing — post-processing audio (EQ, normalization, filtering) to improve quality. |
| **CUDA** | Compute Unified Device Architecture —

---
*Curated by Raphael from Git + RAG on 2026-12-16 07:00 AM EST.*
