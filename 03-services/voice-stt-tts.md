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

- **Model**: `kokoro-v1.0.onnx` — the quantized Kokoro-82M ONNX graph
- **Voices**: `voices-v1.0.bin` — pre-built voice embeddings
- **DSP**: `raphael_dsp.json` — custom post-processing config (EQ, normalization, etc.)

The `get_engine()` function instantiates `Kokoro(MODEL_PATH, VOICES_PATH)` on first call. `get_dsp()` loads the JSON config similarly. The `apply_raphael_dsp()` function takes raw numpy audio and sample rate, applies the DSP chain, and returns encoded bytes.

The service is wired into `config.py` via:

```
TTS_URL = os.getenv("TTS_URL", f"http://{ORIN_NANO_HOST}:8880/v1/audio/speech")
```

### Faster-Whisper STT

Exposed at `STT_URL` (`http://orin-nano:8001/v1/audio/transcriptions`). The endpoint follows the OpenAI audio transcription API shape, making it a drop-in replacement for any client expecting that interface.

### Legacy Piper TTS (AGX Orin)

The original Piper deployment used `en_US-amy-medium` as the base voice model. A custom "Raphael" voice was fine-tuned using PyTorch Lightning on the ThinkPad P53, then exported to ONNX via `piper.train.export_onnx`. The `migrate-raphael-voice.yml` playbook handles the full pipeline:

1. Find the latest `.ckpt` checkpoint on `thinkpad-p53`
2. Export to `raphael.onnx` + `raphael.onnx.json`
3. Fetch artifacts to `ai-master` staging (`/tmp/raphael-voice/`)
4. Copy to `agx-orin` at `/opt/raphael-multimodal/tts/voices/`
5. Restart `raphael-tts` and verify health at `http://localhost:8880/health`
6. Retire legacy services on `thinkpad-p53` and `worker-01`

### GPT-SoVITS Nightly Training

The `nightly-tts-train.yml` playbook deploys an autonomous voice optimizer on `orin-nano`:

- **Script**: `/opt/raphael-tts-dataset/train_sage/autonomous_voice_optimizer.py`
- **Venv**: `/opt/gpt-sovits/venv`
- **Systemd service**: `raphael-tts-nightly-train.service` (Type=oneshot)
- **Timer**: `raphael-tts-nightly-train.timer` — fires daily at 03:00
- **Sudoers**: `maynard` gets passwordless `systemctl` control for `gpt-sovits-backend` and `raphael-tts` only

The `LD_LIBRARY_PATH` is set to include CUDA 12.6 libraries for aarch64, cuDSS, and cuSPARSELT — all required for GPU-accelerated training on the Orin Nano's ARM architecture.

## Deployment & Wiring

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8001` | Faster-Whisper STT | HTTP |
| `8880` | Kokoro TTS / Piper TTS | HTTP |

### Systemd Units

| Unit | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `orin-nano`, `agx-orin` | long-running | manual/boot |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | timer 03:00 |
| `gpt-sovits-backend` | `orin-nano` | long-running | manual/boot |

### Ansible Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-kokoro.yml` | `orin-nano` | Deploy Kokoro sidecar |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper + training |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Native Alpine Piper |
| `migrate-raphael-voice.yml` | multi-host | Export & deploy custom voice |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS nightly training |
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` | Kokoro server code |

### Key Paths

| Path | Host | Contents |
|---|---|---|
| `/opt/raphael-multimodal/tts` | `orin-nano` | Kokoro server + models |
| `/opt/raphael-tts` | `thinkpad-p53` | Piper training + scripts |
| `/opt/piper/voices` | `thinkpad-p53` | Piper ONNX models |
| `/opt/gpt-sovits/venv` | `orin-nano` | GPT-SoVITS Python venv |
| `/opt/raphael-tts-dataset/train_sage` | `orin-nano` | Nightly training scripts |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **STT** | Speech-to-Text — converting spoken audio into written text |
| **T

---
*Curated by Raphael from Git + RAG on 2026-12-20 02:11 PM EST.*
