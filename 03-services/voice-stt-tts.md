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

- **`MODEL_PATH`** → `kokoro-v1.0.onnx` — the quantized Kokoro-82M model
- **`VOICES_PATH`** → `voices-v1.0.bin` — pre-built voice embeddings
- **`DSP_PATH`** → `raphael_dsp.json` — custom post-processing config (EQ, normalization, etc.)

The `get_engine()` and `get_dsp()` functions use a singleton pattern — the ONNX model and DSP config are loaded once on first request and cached in module-level globals (`_kokoro`, `_dsp`). The `apply_raphael_dsp()` function takes raw audio from Kokoro and applies the configured DSP chain before returning bytes.

The service is consumed via `TTS_URL` (`http://orin-nano:8880/v1/audio/speech`), following the OpenAI TTS API convention.

### STT — Faster-Whisper

Faster-Whisper runs on `orin-nano` port `8001`, exposing `/v1/audio/transcriptions`. It's configured via the `STT_URL` environment variable in `config.py`, defaulting to `http://orin-nano.home:8001/v1/audio/transcriptions`.

### Legacy Piper TTS

The original Piper deployment used `en_US-amy-medium` as the base voice. A fine-tuned "Raphael" voice was trained on the ThinkPad P53 using PyTorch Lightning, then exported to ONNX via `migrate-raphael-voice.yml`. The playbook:

1. Finds the latest `.ckpt` checkpoint on `thinkpad-p53`
2. Exports it to `raphael.onnx` + `raphael.onnx.json`
3. Fetches artifacts to `ai-master` staging
4. Deploys to `agx-orin` at `/opt/raphael-multimodal/tts/voices/`
5. Restarts `raphael-tts` and verifies health at `localhost:8880/health`
6. Retires legacy services on `worker-01`

### Nightly GPT-SoVITS Training

The `nightly-tts-train.yml` playbook configures autonomous voice optimization on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`
- Creates a sudoers rule allowing `maynard` to control `gpt-sovits-backend` and `raphael-tts` services without password
- Installs `raphael-tts-nightly-train.service` (Type=oneshot) with CUDA library paths for GPT-SoVITS
- Activates a daily timer at **03:00 AM**

## Deployment & Wiring

### Ports & Endpoints

| Service | Port | Endpoint |
|---|---|---|
| Faster-Whisper STT | `8001` | `/v1/audio/transcriptions` |
| Kokoro TTS | `8880` | `/v1/audio/speech` |
| Kokoro Health | `8880` | `/health` |

### Systemd Services

| Unit | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `orin-nano` | service | manual/boot |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | 03:00 timer |
| `gpt-sovits-backend` | `orin-nano` | service | manual/boot |

### Key Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper setup |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Alpine native ONNX TTS |
| `migrate-raphael-voice.yml` | `thinkpad-p53` → `agx-orin` | Voice export & deploy |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS nightly training |

### Environment Variables (from `config.py`)

```
STT_URL=http://orin-nano.home:8001/v1/audio/transcriptions
TTS_URL=http://orin-nano.home:8880/v1/audio/speech
```

Both are overridable via `.env`. The `ORIN_NANO_HOST` variable defaults to `orin-nano.home` and is used as the base for both STT and TTS URLs.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **STT** | Speech-to-Text — converting spoken audio into written text |
| **TTS** | Text-to-Speech — converting written text into spoken audio |
| **ONNX** | Open Neural Network Exchange — an open format for representing ML models that runs across different frameworks and hardware |
| **DSP** | Digital Signal Processing — post-processing audio (EQ, normalization, filtering) to improve quality |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated workloads |
| **FastAPI** | A modern Python web framework for building APIs, used here to serve TTS/STT endpoints |
| **GPT-SoVITS** | A voice cloning and TTS model that can generate speech from short voice samples |
| **Kokoro-82M** |

---
*Curated by Raphael from Git + RAG on 2026-12-15 08:44 AM EST.*
