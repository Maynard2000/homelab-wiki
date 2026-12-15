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

- **`_kokoro`** — a `Kokoro` instance initialized from `kokoro-v1.0.onnx` and `voices-v1.0.bin` on first call.
- **`_dsp`** — the `raphael_dsp.json` dictionary, loaded once and cached.
- **`apply_raphael_dsp(audio, sr)`** — post-processes raw numpy audio arrays through the DSP config before encoding to bytes.

The service is reachable at `TTS_URL` (`http://orin-nano:8880/v1/audio/speech`), configured in `config.py` and consumed by the lab-runner for voice responses.

### Faster-Whisper STT

Faster-Whisper runs on port `8001` on the Orin Nano, exposing an OpenAI-compatible `/v1/audio/transcriptions` endpoint. The URL is set via `STT_URL` in `config.py` and defaults to `http://orin-nano.home:8001/v1/audio/transcriptions`.

### Legacy Piper TTS (Retired)

The original Piper deployment used `en_US-amy-medium` as the base voice. Two Ansible playbooks handled deployment:

- **`deploy_raphael_tts_ubuntu.yml`** — targeted `thinkpad-p53`, installed `onnxruntime-gpu` in a venv at `/opt/piper`, downloaded the ONNX model, and deployed a `server.py` HTTP server using `ThreadingHTTPServer` with CUDA execution provider.
- **`deploy_raphael_tts_alpine.yml`** — targeted `worker-01`, used native Alpine packages (`py3-onnxruntime`, `espeak-ng`) for zero-compilation deployment.

Both playbooks created the directory structure under `/opt/raphael-tts` with `models/`, `refs/`, `output/`, and `scripts/` subdirectories.

### Voice Fine-Tuning & Migration

The `migrate-raphael-voice.yml` playbook orchestrated the full voice migration:

1. **Export** — found the latest PyTorch Lightning `.ckpt` on `thinkpad-p53`, exported it to `raphael.onnx` via `piper.train.export_onnx`.
2. **Deploy** — copied `raphael.onnx` + `raphael.onnx.json` to `agx-orin` at `/opt/raphael-multimodal/tts/voices/`, restarted `raphael-tts`, and verified health at `http://localhost:8880/health`.
3. **Retire** — stopped and disabled `raphael-tts` on both `thinkpad-p53` and `worker-01`.

### GPT-SoVITS Nightly Training

The `nightly-tts-train.yml` playbook configures autonomous voice optimization on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`.
- Creates a systemd oneshot service (`raphael-tts-nightly-train.service`) running under user `maynard` with CUDA library paths for GPT-SoVITS.
- Grants passwordless `sudo` for `gpt-sovits-backend` and `raphael-tts` service control via `/etc/sudoers.d/raphael-tts-train`.
- Activates a daily timer at **03:00 AM** via `raphael-tts-nightly-train.timer`.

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
| `raphael-tts` | `orin-nano` | service | Manual/dep |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | Timer 03:00 |
| `gpt-sovits-backend` | `orin-nano` | service | Manual |

### Key Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-kokoro.yml` | `orin-nano` | Deploy Kokoro sidecar |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper (Ubuntu) |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Legacy Piper (Alpine) |
| `migrate-raphael-voice.yml` | Multi-host | Export & migrate voice |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS nightly |

### Environment Variables

All voice URLs are defined in `config.py` and overridable via `.env`:

- `STT_URL` — defaults to `http://orin-nano.home:8001/v1/audio/transcriptions`
- `TTS_URL` — defaults to `http://orin-nano.home:8880/v1/audio/speech`

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS**

---
*Curated by Raphael from Git + RAG on 2026-12-15 05:15 AM EST.*
