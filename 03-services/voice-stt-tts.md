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
- **`apply_raphael_dsp(audio, sr)`** — applies the DSP configuration (EQ, normalization, etc.) to raw audio arrays before encoding to bytes.

Model paths are templated via Ansible (`{{ kokoro_dir }}`), resolving to `/opt/raphael-multimodal/tts` at deploy time. The service exposes a `/health` endpoint used by deployment playbooks for post-deploy verification.

### STT Endpoint

Configured in `config.py` as:

```
STT_URL = http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions
```

This follows the OpenAI Whisper API contract, making it a drop-in replacement for any client expecting OpenAI's transcription endpoint.

### TTS Endpoint

Also in `config.py`:

```
TTS_URL = http://{ORIN_NANO_HOST}:8880/v1/audio/speech
```

Both URLs resolve through `ORIN_NANO_HOST` (defaulting to `orin-nano.home`), keeping the configuration portable across environments.

### Legacy Piper TTS

The original Piper deployment used `en_US-amy-medium` as a base voice. The `deploy_raphael_tts_ubuntu.yml` playbook set up a full pipeline on the ThinkPad P53:

1. Installed `onnxruntime-gpu`, `espeak-ng`, and `ffmpeg` in a Python venv at `/opt/piper`.
2. Downloaded the ONNX model and config from HuggingFace.
3. Deployed a `server.py` using `ThreadingHTTPServer` with CUDA execution provider for GPU-accelerated inference.

The `deploy_raphael_tts_alpine.yml` playbook deployed a lighter variant on Alpine-based worker nodes using `py3-onnxruntime` (no C++ compilation needed).

### Voice Fine-Tuning & Migration

The `migrate-raphael-voice.yml` playbook orchestrates the full voice lifecycle:

1. **Export** — finds the latest PyTorch Lightning checkpoint on `thinkpad-p53`, exports it to `raphael.onnx` via `piper.train.export_onnx`.
2. **Deploy** — copies the ONNX model + config to `agx-orin` at `/opt/raphael-multimodal/tts/voices/`, restarts `raphael-tts`, and verifies health at `localhost:8880/health`.
3. **Retire** — stops and disables legacy `raphael-tts` services on `thinkpad-p53` and `worker-01`.

### Nightly GPT-SoVITS Training

The `nightly-tts-train.yml` playbook configures autonomous voice optimization on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`.
- Creates a systemd oneshot service (`raphael-tts-nightly-train.service`) running under user `maynard` with CUDA library paths for GPT-SoVITS.
- Grants passwordless `sudo` for `gpt-sovits-backend` and `raphael-tts` service control via `/etc/sudoers.d/raphael-tts-train`.
- Activates a daily timer at **03:00 AM** to trigger training runs.

## Deployment & Wiring

### Ports

| Port | Service | Protocol |
|---|---|---|
| `8001` | Faster-Whisper STT | HTTP (OpenAI-compat) |
| `8880` | Kokoro TTS / Piper TTS | HTTP |

### Systemd Services

| Unit | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `orin-nano`, `agx-orin` | long-running | Manual/boot |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | Timer (03:00) |
| `gpt-sovits-backend` | `orin-nano` | long-running | Manual/boot |

### Key Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-kokoro.yml` | `orin-nano` | Deploy Kokoro-82M sidecar |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper TTS + training |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Lightweight Alpine TTS |
| `migrate-raphael-voice.yml` | Multi-host | Export, deploy, retire voice |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS nightly training |

### Environment Variables

All voice endpoints are controlled via `config.py` environment variables:

- `STT_URL` — Faster-Whisper transcription endpoint
- `TTS_URL` — Kokoro/Piper speech synthesis endpoint
- `ORIN_NANO_HOST` — base hostname for both services

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **STT** | Speech-to-Text — converting audio input into written text transcription. |
| **TTS** | Text-to-Speech

---
*Curated by Raphael from Git + RAG on 2026-12-17 03:46 AM EST.*
