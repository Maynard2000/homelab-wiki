# Speech-to-Text (STT) & Text-to-Speech (TTS)

## Purpose & Architecture

The homelab's voice pipeline gives Raphael the ability to **listen** (STT) and **speak** (TTS). Both capabilities run on the Orin Nano (`orin-nano` / `192.168.1.116`), leveraging its CUDA-accelerated ARM GPU for real-time inference. The stack comprises three TTS engines and one STT service:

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

- **`kokoro-v1.0.onnx`** — the quantized Kokoro-82M model weights
- **`voices-v1.0.bin`** — pre-built voice embeddings
- **`raphael_dsp.json`** — custom DSP post-processing config (EQ, normalization)

The `get_engine()` and `get_dsp()` functions initialize `_kokoro` and `_dsp` on first call, avoiding cold-start overhead. The `apply_raphael_dsp()` function processes raw audio arrays through the DSP config before encoding to bytes.

### Faster-Whisper STT

Referenced via `STT_URL` in `config.py`:

```
STT_URL = os.getenv("STT_URL", f"http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions")
```

This exposes an OpenAI-compatible `/v1/audio/transcriptions` endpoint, making it a drop-in replacement for any client expecting the OpenAI Whisper API format.

### TTS URL

The production TTS endpoint is configured as:

```
TTS_URL = os.getenv("TTS_URL", f"http://{ORIN_NANO_HOST}:8880/v1/audio/speech")
```

### Legacy Piper Deployment

The original Piper TTS was deployed via two Ansible playbooks:

- **`deploy_raphael_tts_ubuntu.yml`** — targets Ubuntu nodes (ThinkPad P53). Installs `onnxruntime-gpu` in a venv at `/opt/piper/venv`, downloads `en_US-amy-medium.onnx` + `.json` to `/opt/piper/voices/`, and deploys a `server.py` HTTP server using `ThreadingHTTPServer` with CUDA execution provider.
- **`deploy_raphael_tts_alpine.yml`** — targets Alpine worker nodes. Uses `apk` packages (`py3-onnxruntime`, `py3-numpy`, `espeak-ng`) for zero-compilation deployment to `/opt/raphael-tts/`.

Both playbooks also deploy a reference audio extraction script (`extract_ref.sh`) that pulls a clip from YouTube via `yt-dlp` and normalizes it with `ffmpeg` (highpass 120 Hz, lowpass 8 kHz, loudnorm to -16 LUFS).

### Voice Fine-Tuning & Migration

The **`migrate-raphael-voice.yml`** playbook handles the full voice lifecycle:

1. Finds the latest PyTorch Lightning `.ckpt` on `thinkpad-p53`
2. Exports it to `raphael.onnx` via `piper.train.export_onnx`
3. Copies the ONNX model + config to `agx-orin` at `/opt/raphael-multimodal/tts/voices/`
4. Restarts `raphael-tts` on `agx-orin` and verifies health at `http://localhost:8880/health`
5. Stops and disables legacy `raphael-tts` on `worker-01`

### Nightly GPT-SoVITS Training

The **`nightly-tts-train.yml`** playbook configures autonomous voice optimization on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`
- Creates a sudoers rule allowing `maynard` to control `gpt-sovits-backend` and `raphael-tts` services without password
- Installs a **systemd oneshot service** (`raphael-tts-nightly-train.service`) with `LD_LIBRARY_PATH` pointing to CUDA 12.6 and GPT-SoVITS venv libraries
- Activates a **daily timer** at 03:00 AM via `raphael-tts-nightly-train.timer`

## Deployment & Wiring

### Ports & Endpoints

| Service | Port | Endpoint | Host |
|---|---|---|---|
| Faster-Whisper STT | `8001` | `/v1/audio/transcriptions` | `orin-nano` |
| Kokoro TTS | `8880` | `/v1/audio/speech` | `orin-nano` |
| Piper TTS (legacy) | `8880` | `/health` | `agx-orin` |

### Systemd Units

| Unit | Type | Host | Trigger |
|---|---|---|---|
| `raphael-tts` | service | `agx-orin` | manual/restart |
| `raphael-tts-nightly-train` | oneshot | `orin-nano` | timer 03:00 |
| `raphael-tts-nightly-train.timer` | timer | `orin-nano` | daily |
| `gpt-sovits-backend` | service | `orin-nano` | controlled by optimizer |

### Ansible Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper + venv |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Alpine Piper native |
| `migrate-raphael-voice.yml` | P53 → AGX Orin | Export & deploy ONNX |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS nightly |
| `deploy-orin-kokoro.yml` | `orin-nano` | Kokoro-82M sidecar |

### Key File Paths

---
*Curated by Raphael from Git + RAG on 2026-12-13 10:15 PM EST.*
