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
- **`apply_raphael_dsp(audio, sr)`** — post-processes raw NumPy audio arrays through the DSP config before returning encoded bytes.

Model paths are templated via Ansible (`{{ kokoro_dir }}`) and resolve to `/opt/raphael-multimodal/tts/` on the Orin Nano.

### STT Endpoint

Configured in `config.py` as:

```
STT_URL = http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions
TTS_URL = http://{ORIN_NANO_HOST}:8880/v1/audio/speech
```

Both use the `orin-nano.home` hostname by default, overridable via environment variables.

### Legacy Piper TTS

Deployed via `deploy_raphael_tts_ubuntu.yml` and `deploy_raphael_tts_alpine.yml`. The Ubuntu variant installs `onnxruntime-gpu` in a venv at `/opt/piper/venv`, downloads the `en_US-amy-medium` model, and runs a `ThreadingHTTPServer` with CUDA execution provider. The Alpine variant uses native `py3-onnxruntime` packages for zero-compilation deployment. Both create the directory tree under `/opt/raphael-tts/` with subdirectories for `models`, `refs`, `output`, and `scripts`.

### Voice Fine-Tuning & Migration

The `migrate-raphael-voice.yml` playbook handles the full pipeline:

1. Finds the latest PyTorch Lightning `.ckpt` on `thinkpad-p53`
2. Exports it to `raphael.onnx` via `piper.train.export_onnx`
3. Fetches the ONNX artifacts to `ai-master` staging
4. Deploys to `agx-orin` at `/opt/raphael-multimodal/tts/voices/`
5. Restarts `raphael-tts` and verifies health at `http://localhost:8880/health`
6. Retires legacy services on `worker-01`

### GPT-SoVITS Nightly Training

Deployed via `nightly-tts-train.yml` to `orin-nano`. The `autonomous_voice_optimizer.py` script runs under a systemd oneshot service (`raphael-tts-nightly-train.service`) triggered by a daily 03:00 AM timer. It uses a dedicated venv at `/opt/gpt-sovits/venv` with CUDA library paths configured for the ARM aarch64 platform. A sudoers rule (`/etc/sudoers.d/raphael-tts-train`) grants `maynard` passwordless control over `gpt-sovits-backend` and `raphael-tts` services only.

## Deployment & Wiring

### Ports

| Port | Service | Protocol |
|---|---|---|
| `8001` | Faster-Whisper STT | HTTP |
| `8880` | Kokoro / Piper TTS | HTTP |

### Systemd Units

| Unit | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `orin-nano` | service | manual/boot |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | 03:00 timer |
| `gpt-sovits-backend` | `orin-nano` | service | manual/boot |

### Key Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-kokoro.yml` | `orin-nano` | Deploy Kokoro sidecar |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper + venv |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Native Alpine Piper |
| `migrate-raphael-voice.yml` | multi-host | Export & deploy fine-tuned voice |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS nightly optimizer |

### Environment Variables

All voice endpoints are configurable via `.env`:

- `STT_URL` — transcription endpoint (default: `orin-nano:8001`)
- `TTS_URL` — speech synthesis endpoint (default: `orin-nano:8880`)
- `ORIN_NANO_HOST` — hostname override (default: `orin-nano.home`)

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Meaning |
|---|---|
| **STT** | Speech-to-Text — converting audio to written text |
| **TTS** | Text-to-Speech — converting written text to audio |
| **ONNX** | Open Neural Network Exchange — an open format for ML models that enables cross-platform inference |
| **DSP** | Digital Signal Processing — post-processing audio (filtering, normalization, effects) |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's GPU computing platform |
| **FastAPI** | A modern Python web framework for building APIs with automatic docs |
| **PyTorch Lightning** | A lightweight wrapper around PyTorch that organizes training code |
| **GPT-SoVITS** | A

---
*Curated by Raphael from Git + RAG on 2026-12-19 07:35 PM EST.*
