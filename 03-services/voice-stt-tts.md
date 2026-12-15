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
- **`get_dsp()`** — reads `raphael_dsp.json` once, caching in `_dsp`.
- **`apply_raphael_dsp(audio, sr)`** — post-processes raw numpy audio arrays through the DSP config before encoding to bytes.

Model and voices paths are templated via Ansible (`{{ kokoro_dir }}`), resolving to `/opt/raphael-multimodal/tts`. The service listens on port **8880** and exposes `/v1/audio/speech` (matching `TTS_URL` in `config.py`) plus a `/health` endpoint.

### Faster-Whisper STT

Faster-Whisper runs on `orin-nano` at port **8001**, exposing `/v1/audio/transcriptions`. The URL is configured via `STT_URL` in `config.py`, defaulting to `http://orin-nano.home:8001/v1/audio/transcriptions`. It provides an OpenAI-compatible API, making it a drop-in replacement for cloud transcription services.

### Legacy Piper TTS

The original Piper deployment used `en_US-amy-medium` as a base voice. Two Ansible playbooks handled deployment:

- **`deploy_raphael_tts_ubuntu.yml`** — targets Ubuntu nodes (e.g., `thinkpad-p53`). Installs `onnxruntime-gpu` in a venv at `/opt/piper`, downloads the ONNX model and JSON config, and deploys a `server.py` that uses `CUDAExecutionProvider` for GPU-accelerated inference. Phonemization is handled by `espeak-ng`.
- **`deploy_raphael_tts_alpine.yml`** — targets Alpine-based worker nodes (e.g., `worker-01`). Uses `apk` packages (`py3-onnxruntime`, `py3-numpy`, `espeak-ng`) for zero-compilation deployment. Also includes a reference audio extraction script (`extract_ref.sh`) that pulls a clip from YouTube via `yt-dlp` and normalizes it with `ffmpeg` (highpass/lowpass filtering, loudness normalization to −16 LUFS).

### Voice Fine-Tuning & Migration

The **`migrate-raphael-voice.yml`** playbook orchestrates the full voice migration in three stages:

1. **Export on `thinkpad-p53`** — finds the latest PyTorch Lightning checkpoint (`.ckpt`), exports it to `raphael.onnx` via `piper.train.export_onnx`, and fetches the artifacts to the Ansible control node.
2. **Deploy to `agx-orin`** — copies `raphael.onnx` and `raphael.onnx.json` to `/opt/raphael-multimodal/tts/voices`, restarts `raphael-tts`, and verifies health at `http://localhost:8880/health`.
3. **Retire legacy** — stops and disables `raphael-tts` on `worker-01` (and `thinkpad-p53`).

### GPT-SoVITS Nightly Training

The **`nightly-tts-train.yml`** playbook configures autonomous voice optimization on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage`.
- Creates a systemd oneshot service (`raphael-tts-nightly-train.service`) with `LD_LIBRARY_PATH` pointing to CUDA 12.6 and GPT-SoVITS venv libraries.
- Grants `maynard` passwordless `systemctl` access to `gpt-sovits-backend` and `raphael-tts` only (via `/etc/sudoers.d/raphael-tts-train`).
- Activates a **03:00 AM daily timer** (`raphael-tts-nightly-train.timer`).

## Deployment & Wiring

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8001` | Faster-Whisper STT | HTTP |
| `8880` | Kokoro TTS / Piper TTS | HTTP |

### Systemd Units

| Unit | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `orin-nano`, `agx-orin` | service | manual/boot |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | 03:00 timer |
| `gpt-sovits-backend` | `orin-nano` | service | manual/boot |

### Key Paths

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/tts` | Kokoro sidecar root |
| `/opt/piper` | Legacy Piper server + venv |
| `/opt/raphael-tts` | TTS models, refs, scripts |
| `/opt/raphael-tts-dataset/train_sage` | GPT-SoVITS training |
| `/opt/gpt-sovits/venv` | GPT-SoVITS Python venv |

### Config.py Integration

Both services are wired into the lab's central `config.py`:

```python
STT_URL = os.getenv("STT_URL", f"http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions")
TTS_URL = os.getenv("TTS_URL", f"http://{ORIN_NANO_HOST}:888

---
*Curated by Raphael from Git + RAG on 2026-12-15 12:56 AM EST.*
