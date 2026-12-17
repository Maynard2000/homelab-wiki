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

Two global singletons (`_kokoro`, `_dsp`) are initialized on first request via `get_engine()` and `get_dsp()`. The `apply_raphael_dsp()` function post-processes raw NumPy audio arrays through the DSP config before encoding to output bytes.

### STT Endpoint

Configured in `config.py`:

```
STT_URL = http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions
TTS_URL = http://{ORIN_NANO_HOST}:8880/v1/audio/speech
```

Both resolve to `orin-nano.home` by default. The STT endpoint follows the OpenAI Whisper API shape, making it a drop-in replacement for any client expecting `openai.audio.transcriptions.create()`.

### Legacy Piper TTS (Historical)

The original Piper deployment used `en_US-amy-medium` as a base voice. Two Ansible playbooks handled deployment:

- **`deploy_raphael_tts_ubuntu.yml`** — targets Ubuntu nodes (ThinkPad P53). Installs `onnxruntime-gpu` in a venv at `/opt/piper/venv`, downloads the ONNX model to `/opt/piper/voices/`, and deploys a `ThreadingHTTPServer`-based Python server that uses `espeak-ng` for phoneme ID mapping and CUDA inference via ONNX Runtime.
- **`deploy_raphael_tts_alpine.yml`** — targets Alpine-based worker nodes. Uses `apk` packages (`py3-onnxruntime`, `py3-numpy`, `espeak-ng`) for zero-compilation deployment to `/opt/raphael-tts/`.

### Voice Fine-Tuning & Export

The `migrate-raphael-voice.yml` playbook orchestrates the full voice migration pipeline:

1. **Find** the latest PyTorch Lightning checkpoint (`.ckpt`) on `thinkpad-p53`
2. **Export** to ONNX via `piper.train.export_onnx`
3. **Fetch** artifacts to `ai-master` staging at `/tmp/raphael-voice/`
4. **Deploy** `raphael.onnx` + `raphael.onnx.json` to `agx-orin` at `/opt/raphael-multimodal/tts/voices/`
5. **Restart** `raphael-tts` on `agx-orin` and verify health at `http://localhost:8880/health`
6. **Retire** legacy services on `thinkpad-p53` and `worker-01`

### GPT-SoVITS Nightly Training

The `nightly-tts-train.yml` playbook configures autonomous voice optimization on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`
- Uses a dedicated venv at `/opt/gpt-sovits/venv` with CUDA library paths for aarch64
- Grants `maynard` passwordless sudo for `gpt-sovits-backend` and `raphael-tts` service control only
- Runs as a `oneshot` systemd unit triggered by `raphael-tts-nightly-train.timer` at **03:00 AM daily**

## Deployment & Wiring

### Ports & Endpoints

| Port | Service | Protocol |
|---|---|---|
| `8001` | Faster-Whisper STT | HTTP (OpenAI-compat) |
| `8880` | Kokoro TTS / Piper TTS | HTTP |

### Systemd Units

| Unit | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `orin-nano` | service | on-demand |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | timer (03:00) |
| `gpt-sovits-backend` | `orin-nano` | service | on-demand |

### Key Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-kokoro.yml` | `orin-nano` | Deploy Kokoro sidecar |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper (Ubuntu) |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Legacy Piper (Alpine) |
| `migrate-raphael-voice.yml` | multi-host | Export & deploy fine-tuned voice |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS nightly training |

### Environment Variables

All voice endpoints are configured in `config.py` and overridable via `.env`:

- `STT_URL` — transcription endpoint (default: `orin-nano:8001`)
- `TTS_URL` — speech synthesis endpoint (default: `orin-nano:8880`)
- `ORIN_NANO_HOST` — resolves to `orin-nano.home`

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |

---
*Curated by Raphael from Git + RAG on 2026-12-17 03:39 PM EST.*
