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

- **`_kokoro`** — instantiated on first request via `Kokoro(MODEL_PATH, VOICES_PATH)`
- **`_dsp`** — loaded from `raphael_dsp.json` on first request

Key paths:

| File | Purpose |
|---|---|
| `kokoro-v1.0.onnx` | Quantized model weights |
| `voices-v1.0.bin` | Voice embedding binary |
| `raphael_dsp.json` | Custom DSP post-processing config |

The `apply_raphael_dsp()` function takes raw NumPy audio arrays and the sample rate, applies the DSP chain from the JSON config, and returns processed audio bytes. The endpoint is exposed at `TTS_URL` (`http://orin-nano:8880/v1/audio/speech`).

### STT Endpoint

Configured in `config.py` as:

```
STT_URL = http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions
```

This follows the OpenAI Whisper API convention, making it a drop-in replacement for any client expecting that schema.

### Legacy Piper TTS (Historical)

The original Piper deployment used `en_US-amy-medium` as the base voice model. A custom "Raphael" voice was fine-tuned using PyTorch Lightning checkpoints on the ThinkPad P53, then exported to ONNX via `piper.train.export_onnx`. The `migrate-raphael-voice.yml` playbook handles the full pipeline:

1. Find the latest `.ckpt` on `thinkpad-p53`
2. Export to `raphael.onnx` + `raphael.onnx.json`
3. Fetch artifacts to `ai-master` staging
4. Deploy to `agx-orin` at `/opt/raphael-multimodal/tts/voices/`
5. Restart `raphael-tts` and verify health at `http://localhost:8880/health`
6. Retire legacy services on `worker-01`

### GPT-SoVITS Nightly Training

The `nightly-tts-train.yml` playbook configures autonomous voice optimization on `orin-nano`:

- **Script**: `/opt/raphael-tts-dataset/train_sage/autonomous_voice_optimizer.py`
- **Virtualenv**: `/opt/gpt-sovits/venv`
- **Systemd service**: `raphael-tts-nightly-train.service` (Type=oneshot)
- **Timer**: `raphael-tts-nightly-train.timer` — fires daily at 03:00
- **CUDA libs**: `LD_LIBRARY_PATH` includes cudss, cusparselt, and CUDA 12.6 paths

A sudoers rule (`/etc/sudoers.d/raphael-tts-train`) grants `maynard` passwordless control over `gpt-sovits-backend` and `raphael-tts` services only.

## Deployment & Wiring

### Ports & URLs

| Service | Port | URL Pattern |
|---|---|---|
| STT (Faster-Whisper) | `8001` | `/v1/audio/transcriptions` |
| TTS (Kokoro) | `8880` | `/v1/audio/speech` |
| TTS Health | `8880` | `/health` |

### Systemd Services

| Unit | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `orin-nano` | long-running | manual/boot |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | timer 03:00 |
| `gpt-sovits-backend` | `orin-nano` | long-running | manual/boot |

### Ansible Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-kokoro.yml` | `orin-nano` | Deploy Kokoro sidecar |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper + training |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Legacy Alpine Piper |
| `migrate-raphael-voice.yml` | multi-host | Export & deploy custom voice |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS nightly training |

### Environment Variables (config.py)

```python
STT_URL = "http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions"
TTS_URL = "http://{ORIN_NANO_HOST}:8880/v1/audio/speech"
```

Both resolve via `ORIN_NANO_HOST` (default: `orin-nano.home`), keeping the pipeline portable across DNS or IP-based configurations.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **STT** | Speech-to-Text — converting spoken audio into written text |
| **TTS** | Text-to-Speech — converting written text into spoken audio |
| **ONNX** | Open Neural Network Exchange — an open format for representing ML models, enabling cross-platform inference |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio (equalization, normalization, filtering) |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform for GPU acceleration |
| **FastAPI** |

---
*Curated by Raphael from Git + RAG on 2026-12-16 10:44 AM EST.*
