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
- **`apply_raphael_dsp(audio, sr)`** — applies the DSP configuration (EQ, normalization, etc.) to raw audio arrays before encoding.

Model artifacts are templated via Ansible variables (`{{ kokoro_dir }}`) and deployed by `deploy-orin-kokoro.yml`.

### STT Endpoint

Configured in `config.py`:

```
STT_URL = os.getenv("STT_URL",
    f"http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions")
```

The endpoint follows the OpenAI Whisper API contract, accepting audio files and returning transcription JSON.

### TTS Endpoint

```
TTS_URL = os.getenv("TTS_URL",
    f"http://{ORIN_NANO_HOST}:8880/v1/audio/speech")
```

Both URLs resolve to `orin-nano.home` by default, overridable via `.env`.

### Legacy Piper Pipeline

Two Ansible playbooks handle the original Piper deployment:

- **`deploy_raphael_tts_ubuntu.yml`** — targets `thinkpad-p53`; installs `onnxruntime-gpu` in a venv at `/opt/piper`, downloads `en_US-amy-medium.onnx`, and deploys a `ThreadingHTTPServer`-based synthesis server using CUDA execution provider.
- **`deploy_raphael_tts_alpine.yml`** — targets Alpine-based worker nodes; uses `apk` packages (`py3-onnxruntime`, `espeak-ng`) for zero-compilation deployment at `/opt/raphael-tts`.

### Voice Migration Playbook

`migrate-raphael-voice.yml` orchestrates the full voice lifecycle:

1. Finds the latest PyTorch Lightning `.ckpt` on `thinkpad-p53`.
2. Exports it to `raphael.onnx` via `piper.train.export_onnx`.
3. Fetches artifacts to `ai-master` staging (`/tmp/raphael-voice/`).
4. Copies to `agx-orin` at `/opt/raphael-multimodal/tts/voices/`.
5. Restarts `raphael-tts` and verifies health at `http://localhost:8880/health`.
6. Retires legacy services on `thinkpad-p53` and `worker-01`.

### Nightly GPT-SoVITS Training

`nightly-tts-train.yml` deploys an autonomous voice optimizer to `orin-nano`:

- Script: `/opt/raphael-tts-dataset/train_sage/autonomous_voice_optimizer.py`
- Virtualenv: `/opt/gpt-sovits/venv`
- Systemd service: `raphael-tts-nightly-train.service` (Type=oneshot)
- Timer: `raphael-tts-nightly-train.timer` — fires daily at **03:00 AM**
- Sudoers: grants `maynard` passwordless control over `gpt-sovits-backend` and `raphael-tts` services only

## Deployment & Wiring

### Ports

| Port | Service | Protocol |
|---|---|---|
| `8001` | Faster-Whisper STT | HTTP (OpenAI-compat) |
| `8880` | Kokoro TTS / Piper TTS | HTTP (OpenAI-compat) |

### Systemd Units

| Unit | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `agx-orin` | long-running | manual/restart |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | timer (03:00) |
| `gpt-sovits-backend` | `orin-nano` | long-running | manual/restart |

### Ansible Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-kokoro.yml` | `orin-nano` | Deploy Kokoro-82M sidecar |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper + GPU venv |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Legacy Piper (Alpine) |
| `migrate-raphael-voice.yml` | multi-host | Export & deploy fine-tuned voice |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS nightly training |
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` | Tier-0 service migration |

### Environment Variables

All voice endpoints are configurable via `.env` on the lab-runner:

- `STT_URL` — Whisper transcription endpoint
- `TTS_URL` — Kokoro/Piper speech synthesis endpoint
- `ORIN_NANO_HOST` — resolves to `orin-nano.home` (default)

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **STT** | Speech-to-Text — converting audio recordings into written text via transcription models. |
| **TTS** | Text-to-Speech — synthesizing human-like audio from written text input. |
|

---
*Curated by Raphael from Git + RAG on 2026-12-17 02:54 PM EST.*
