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

- **`MODEL_PATH`** — `/opt/raphael-multimodal/tts/kokoro-v1.0.onnx`
- **`VOICES_PATH`** — `/opt/raphael-multimodal/tts/voices-v1.0.bin`
- **`DSP_PATH`** — `/opt/raphael-multimodal/tts/raphael_dsp.json`

Two global singletons (`_kokoro`, `_dsp`) are initialized on first request via `get_engine()` and `get_dsp()`. The `apply_raphael_dsp()` function post-processes raw NumPy audio arrays through the DSP config before encoding to bytes.

### STT Endpoint

Configured in `config.py`:

```
STT_URL = http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions
TTS_URL = http://{ORIN_NANO_HOST}:8880/v1/audio/speech
```

Both resolve to `orin-nano.home` by default. The STT endpoint follows the OpenAI Whisper API shape, making it a drop-in replacement for any client expecting `/v1/audio/transcriptions`.

### Legacy Piper Pipeline

The original Piper deployment used two Ansible playbooks:

| Playbook | Target | Notes |
|---|---|---|
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Full venv + CUDA ONNX |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Native `apk` packages |

Both install `espeak-ng` for phoneme generation, download `en_US-amy-medium.onnx` + `.json` from HuggingFace, and deploy a Python HTTP server (`server.py`) that runs ONNX inference with `CUDAExecutionProvider` fallback to CPU.

### Voice Migration Playbook

`migrate-raphael-voice.yml` orchestrates the full voice lifecycle:

1. **Export** — Finds the latest PyTorch Lightning `.ckpt` on `thinkpad-p53`, exports to `raphael.onnx` via `piper.train.export_onnx`.
2. **Deploy** — Copies `raphael.onnx` + `.json` to `agx-orin:/opt/raphael-multimodal/tts/voices/`, restarts `raphael-tts`, and verifies health at `http://localhost:8880/health`.
3. **Retire** — Stops and disables legacy `raphael-tts` on `thinkpad-p53` and `worker-01`.

### Nightly GPT-SoVITS Training

`nightly-tts-train.yml` deploys an autonomous voice optimizer to `orin-nano`:

- **Script**: `/opt/raphael-tts-dataset/train_sage/autonomous_voice_optimizer.py`
- **Virtualenv**: `/opt/gpt-sovits/venv`
- **Systemd service**: `raphael-tts-nightly-train.service` (type `oneshot`)
- **Timer**: `raphael-tts-nightly-train.timer` — fires daily at **03:00 AM**
- **Sudoers**: `/etc/sudoers.d/raphael-tts-train` grants `maynard` passwordless control over `gpt-sovits-backend` and `raphael-tts` start/stop/restart only.

The service sets `LD_LIBRARY_PATH` to include CUDA 12.6 libraries for aarch64, cuDSS, and cuSPARSELt.

## Deployment & Wiring

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8001` | Faster-Whisper STT | HTTP (OpenAI-compat) |
| `8880` | Kokoro TTS / Piper TTS | HTTP |

### Systemd Units

| Unit | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `orin-nano`, `agx-orin` | long-running | manual/boot |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | timer 03:00 |
| `raphael-tts-nightly-train.timer` | `orin-nano` | timer | daily |

### Key Playbooks

| Playbook | Purpose |
|---|---|
| `deploy-orin-kokoro.yml` | Deploy Kokoro sidecar to Orin Nano |
| `deploy_raphael_tts_ubuntu.yml` | Legacy Piper on Ubuntu nodes |
| `deploy_raphael_tts_alpine.yml` | Legacy Piper on Alpine nodes |
| `migrate-raphael-voice.yml` | Export → deploy → retire voice |
| `nightly-tts-train.yml` | GPT-SoVITS nightly optimizer |
| `migrate-tier0-to-orin-nano.yml` | Tier-0 service migration |

### Environment Variables (config.py)

```python
STT_URL = os.getenv("STT_URL", f"http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions")
TTS_URL = os.getenv("TTS_URL", f"http://{ORIN_NANO_HOST}:8880/v1/audio/speech")
```

Override via `.env` or shell export. `ORIN_NANO_HOST` defaults to `orin-nano.home`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **STT** | Speech-to

---
*Curated by Raphael from Git + RAG on 2026-12-16 07:45 AM EST.*
