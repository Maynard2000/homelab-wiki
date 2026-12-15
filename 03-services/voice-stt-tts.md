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

- **`_kokoro`** — a `Kokoro` instance initialized from `kokoro-v1.0.onnx` and `voices-v1.0.bin`.
- **`_dsp`** — a dict loaded from `raphael_dsp.json`, containing post-processing parameters (EQ, normalization, etc.).
- **`apply_raphael_dsp(audio, sr)`** — applies the DSP chain to raw numpy audio before encoding to bytes.

The endpoint is exposed at `TTS_URL` (`http://orin-nano:8880/v1/audio/speech`), compatible with the OpenAI TTS API shape.

### Faster-Whisper STT

Faster-Whisper runs on `orin-nano` port `8001`, exposing `/v1/audio/transcriptions`. The URL is configured via the `STT_URL` environment variable in `config.py`, defaulting to `http://orin-nano.home:8001/v1/audio/transcriptions`.

### Legacy Piper TTS (Retired)

The original Piper deployment used `en_US-amy-medium` as a base voice model. Two Ansible playbooks handled deployment:

- **`deploy_raphael_tts_ubuntu.yml`** — targeted `thinkpad-p53`, installed `onnxruntime-gpu` in a venv at `/opt/piper`, downloaded the ONNX model, and deployed a `server.py` using `ThreadingHTTPServer` with CUDA execution provider.
- **`deploy_raphael_tts_alpine.yml`** — targeted `worker-01`, used native Alpine packages (`py3-onnxruntime`, `espeak-ng`) for zero-compilation deployment.

Both playbooks created the directory structure under `/opt/raphael-tts` with subdirectories for `models`, `refs`, `output`, and `scripts`. The Alpine variant also deployed a reference audio extractor script (`extract_ref.sh`) that pulled a clip from YouTube via `yt-dlp` and normalized it with `ffmpeg`.

### Voice Fine-Tuning & Migration

The `migrate-raphael-voice.yml` playbook handled the full voice migration pipeline:

1. **Export** — found the latest PyTorch Lightning checkpoint on `thinkpad-p53`, exported it to `raphael.onnx` via `piper.train.export_onnx`.
2. **Deploy** — copied `raphael.onnx` and `raphael.onnx.json` to `agx-orin` at `/opt/raphael-multimodal/tts/voices`, restarted `raphael-tts`, and verified health at `http://localhost:8880/health`.
3. **Retire** — stopped and disabled legacy `raphael-tts` on both `thinkpad-p53` and `worker-01`.

### GPT-SoVITS Nightly Training

The `nightly-tts-train.yml` playbook configures autonomous voice optimization on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage`.
- Uses a venv at `/opt/gpt-sovits/venv` with CUDA library paths set via `LD_LIBRARY_PATH`.
- Runs as a `oneshot` systemd service (`raphael-tts-nightly-train.service`) triggered by a timer at **03:00 AM daily**.
- Grants `maynard` passwordless `systemctl` control over `gpt-sovits-backend` and `raphael-tts` services only (via `/etc/sudoers.d/raphael-tts-train`).

## Deployment & Wiring

### Ports & Endpoints

| Service | Endpoint | Protocol |
|---|---|---|
| STT (Whisper) | `orin-nano:8001` | HTTP REST |
| TTS (Kokoro) | `orin-nano:8880` | HTTP REST |
| TTS health | `localhost:8880/health` | HTTP GET |

### Systemd Units

| Unit | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `orin-nano` | service | manual/boot |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | timer 03:00 |
| `gpt-sovits-backend` | `orin-nano` | service | manual/boot |

### Ansible Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper deploy |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Legacy Alpine Piper |
| `migrate-raphael-voice.yml` | multi-host | Export & migrate voice |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS nightly |
| `deploy-orin-kokoro.yml` | `orin-nano` | Kokoro sidecar deploy |

### Environment Variables (config.py)

```
STT_URL = http://orin-nano.home:8001/v1/audio/transcriptions
TTS_URL = http://orin-nano.home:8880/v1/audio/speech
```

Both are overridable via `.env`. The `ORIN_NANO_HOST` variable defaults to `orin-nano.home` and is used as the base for both URLs.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

---
*Curated by Raphael from Git + RAG on 2026-12-14 11:03 PM EST.*
