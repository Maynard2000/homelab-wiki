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

- **`_kokoro`** — instantiated on first call via `Kokoro(MODEL_PATH, VOICES_PATH)`
- **`_dsp`** — loaded from `raphael_dsp.json` on first call

Key paths:

| Artifact | Path |
|---|---|
| Model | `/opt/raphael-multimodal/tts/kokoro-v1.0.onnx` |
| Voices | `/opt/raphael-multimodal/tts/voices-v1.0.bin` |
| DSP config | `/opt/raphael-multimodal/tts/raphael_dsp.json` |

The `apply_raphael_dsp()` function takes raw NumPy audio and sample rate, applies the DSP pipeline from the JSON config, and returns encoded audio bytes. The endpoint is exposed at `TTS_URL` (`http://orin-nano:8880/v1/audio/speech`).

### STT Endpoint

Faster-Whisper runs on port `8001` and exposes an OpenAI-compatible `/v1/audio/transcriptions` endpoint. The URL is configured in `config.py` as:

```
STT_URL = http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions
```

### Legacy Piper TTS (Historical)

The original Piper deployment used `en_US-amy-medium` ONNX models served via a `ThreadingHTTPServer` on Ubuntu nodes. It used `onnxruntime` with `CUDAExecutionProvider` and `espeak-ng` for phoneme ID mapping. Two Ansible playbooks handled deployment:

- **`deploy_raphael_tts_ubuntu.yml`** — full venv setup, Piper server at `/opt/piper/server.py`
- **`deploy_raphael_tts_alpine.yml`** — native Alpine packages (`py3-onnxruntime`, `espeak-ng`), scripts at `/opt/raphael-tts/scripts/`

The fine-tuned "Raphael" voice was exported from a PyTorch Lightning checkpoint on the ThinkPad P53 via `migrate-raphael-voice.yml`, which:

1. Finds the latest `.ckpt` file on `thinkpad-p53`
2. Exports it to `raphael.onnx` using `piper.train.export_onnx`
3. Copies the ONNX model + config to `agx-orin` at `/opt/raphael-multimodal/tts/voices/`
4. Restarts `raphael-tts` on `agx-orin` and verifies health at `http://localhost:8880/health`
5. Stops and disables legacy `raphael-tts` on `worker-01`

### GPT-SoVITS Nightly Training

The `nightly-tts-train.yml` playbook configures autonomous voice optimization on `orin-nano`:

- **Script**: `/opt/raphael-tts-dataset/train_sage/autonomous_voice_optimizer.py`
- **Virtualenv**: `/opt/gpt-sovits/venv`
- **Systemd service**: `raphael-tts-nightly-train.service` (type `oneshot`)
- **Timer**: `raphael-tts-nightly-train.timer` fires daily at **03:00 AM**
- **Sudoers**: `maynard` gets passwordless `systemctl` control for `gpt-sovits-backend` and `raphael-tts` only (via `/etc/sudoers.d/raphael-tts-train`)

The service sets `LD_LIBRARY_PATH` to include CUDA 12.6 libraries for aarch64, ensuring GPU-accelerated training.

## Deployment & Wiring

### Ports & URLs

| Service | Port | URL |
|---|---|---|
| STT (Faster-Whisper) | `8001` | `http://orin-nano:8001` |
| TTS (Kokoro-82M) | `8880` | `http://orin-nano:8880` |
| TTS health check | `8880` | `http://localhost:8880/health` |

### Systemd Units

| Unit | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `orin-nano` | service | manual/boot |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | 03:00 timer |
| `raphael-tts-nightly-train.timer` | `orin-nano` | timer | daily |
| `gpt-sovits-backend` | `orin-nano` | service | manual/boot |

### Ansible Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-kokoro.yml` | `orin-nano` | Deploy Kokoro sidecar |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS training setup |
| `migrate-raphael-voice.yml` | `thinkpad-p53`, `agx-orin`, `worker-01` | Voice export & migration |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper on Ubuntu |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Legacy Piper on Alpine |

### Config.py Integration

Both STT and TTS URLs are resolved from environment variables with defaults pointing to `

---
*Curated by Raphael from Git + RAG on 2026-12-16 01:44 PM EST.*
