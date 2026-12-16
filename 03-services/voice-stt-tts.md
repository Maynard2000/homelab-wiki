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
- **`get_dsp()`** — reads `raphael_dsp.json` on first call, caching in `_dsp`.
- **`apply_raphael_dsp(audio, sr)`** — applies the DSP configuration (EQ, normalization, etc.) to the raw numpy audio array before encoding to bytes.

Model paths are templated via Ansible variables (`{{ kokoro_dir }}`), resolving to `/opt/raphael-multimodal/tts` at deploy time. The service listens on port **8880** and exposes `/v1/audio/speech` (referenced by `TTS_URL` in `config.py`) plus a `/health` endpoint.

### STT — Faster-Whisper

Faster-Whisper runs on `orin-nano` at port **8001**, exposing an OpenAI-compatible `/v1/audio/transcriptions` endpoint. The URL is configured via the `STT_URL` environment variable in `config.py`, defaulting to `http://orin-nano.home:8001/v1/audio/transcriptions`.

### Legacy Piper TTS

The original Piper deployment used `en_US-amy-medium` as the base voice. Two Ansible playbooks handled deployment:

- **`deploy_raphael_tts_ubuntu.yml`** — targets Ubuntu nodes (e.g., `thinkpad-p53`). Installs `onnxruntime-gpu` in a venv at `/opt/piper`, downloads the ONNX model, and deploys a `server.py` that runs a `ThreadingHTTPServer` with CUDA execution provider fallback to CPU.
- **`deploy_raphael_tts_alpine.yml`** — targets Alpine-based worker nodes (e.g., `worker-01`). Uses native `apk` packages (`py3-onnxruntime`, `py3-numpy`, `espeak-ng`) for zero-compilation deployment.

Both playbooks create the directory structure under `/opt/raphael-tts` with subdirectories for `models`, `refs`, `output`, and `scripts`.

### Voice Fine-Tuning & Migration

The **`migrate-raphael-voice.yml`** playbook orchestrates the full voice migration in three phases:

1. **Export on `thinkpad-p53`** — finds the latest PyTorch Lightning `.ckpt` checkpoint, exports it to `raphael.onnx` via `piper.train.export_onnx`, and fetches the artifacts to the Ansible control node.
2. **Deploy to `agx-orin`** — copies `raphael.onnx` and `raphael.onnx.json` to `/opt/raphael-multimodal/tts/voices`, restarts the `raphael-tts` systemd service, and verifies health at `http://localhost:8880/health`.
3. **Retire legacy** — stops and disables `raphael-tts` on `worker-01`.

### Nightly GPT-SoVITS Training

The **`nightly-tts-train.yml`** playbook configures autonomous voice optimization on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`.
- Creates a sudoers rule (`/etc/sudoers.d/raphael-tts-train`) allowing user `maynard` to start/stop/restart `gpt-sovits-backend` and `raphael-tts` without a password.
- Installs a **systemd oneshot service** (`raphael-tts-nightly-train.service`) with CUDA library paths configured via `LD_LIBRARY_PATH` for the GPT-SoVITS venv at `/opt/gpt-sovits/venv`.
- Activates a **daily timer** at 03:00 AM via `raphael-tts-nightly-train.timer`.

## Deployment & Wiring

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8001` | Faster-Whisper STT | HTTP (OpenAI-compat) |
| `8880` | Kokoro TTS / Piper TTS | HTTP |

### Environment Variables (`config.py`)

| Variable | Default Value |
|---|---|
| `STT_URL` | `http://orin-nano.home:8001/v1/audio/transcriptions` |
| `TTS_URL` | `http://orin-nano.home:8880/v1/audio/speech` |

Both resolve through `ORIN_NANO_HOST` (default `orin-nano.home`), making them overridable via `.env`.

### Systemd Units

| Unit | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `orin-nano` | service | manual/dep |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | timer 03:00 |
| `gpt-sovits-backend` | `orin-nano` | service | manual |

### Ansible Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper deploy |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Legacy Alpine deploy |
| `migrate-raphael-voice.yml` | multi-host | Export & migrate voice |

---
*Curated by Raphael from Git + RAG on 2026-12-16 04:45 AM EST.*
