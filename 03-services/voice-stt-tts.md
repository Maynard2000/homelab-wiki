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
- **`get_dsp()`** — loads `raphael_dsp.json` into `_dsp` on first call.
- **`apply_raphael_dsp(audio, sr)`** — applies the DSP configuration to raw numpy audio before encoding to bytes.

Model paths are templated via Ansible (`{{ kokoro_dir }}`), resolving to `/opt/raphael-multimodal/tts` at deploy time. The endpoint is `TTS_URL` (`http://orin-nano:8880/v1/audio/speech`), configured in `config.py`.

### STT — Faster-Whisper

Faster-Whisper runs on `orin-nano` port `8001`, exposing an OpenAI-compatible `/v1/audio/transcriptions` endpoint. The URL is set via `STT_URL` in `config.py`, defaulting to `http://orin-nano.home:8001/v1/audio/transcriptions`.

### Legacy Piper TTS

The original Piper deployment used `en_US-amy-medium` as the base voice. Two Ansible playbooks handled deployment:

- **`deploy_raphael_tts_ubuntu.yml`** — targets Ubuntu nodes (e.g., `thinkpad-p53`). Installs `onnxruntime-gpu`, `espeak-ng`, `ffmpeg`, and `yt-dlp` via apt. Creates a Python venv at `/opt/piper/venv`, downloads the ONNX model and JSON config to `/opt/piper/voices/`, and deploys a `ThreadingHTTPServer`-based `server.py` that uses `CUDAExecutionProvider` for GPU-accelerated inference.
- **`deploy_raphael_tts_alpine.yml`** — targets Alpine-based worker nodes (e.g., `worker-01`). Uses `apk` for zero-compilation native packages (`py3-onnxruntime`, `py3-numpy`, `espeak-ng`). Deploys to `/opt/raphael-tts` with a similar directory structure (`models/`, `refs/`, `output/`, `scripts/`).

Both playbooks also deploy an `extract_ref.sh` script that pulls reference audio from a YouTube clip using `yt-dlp`, then normalizes it with `ffmpeg` (highpass/lowpass filtering, loudness normalization to `-16 LUFS`).

### Voice Fine-Tuning & Migration

The **`migrate-raphael-voice.yml`** playbook handles the full voice migration pipeline:

1. **Export** — finds the latest `.ckpt` checkpoint on `thinkpad-p53` (excluding the base `amy-medium-base.ckpt`), exports it to `raphael.onnx` via `piper.train.export_onnx`, and copies the matching `config.json`.
2. **Deploy** — fetches the exported files to `ai-master` staging, then copies `raphael.onnx` and `raphael.onnx.json` to `agx-orin` at `/opt/raphael-multimodal/tts/voices/`.
3. **Restart & verify** — restarts `raphael-tts` on `agx-orin`, then polls `http://localhost:8880/health` (up to 5 retries) to confirm the service is live.
4. **Retire** — stops and disables legacy `raphael-tts` on `worker-01`.

### GPT-SoVITS Nightly Training

The **`nightly-tts-train.yml`** playbook configures autonomous voice optimization on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`.
- Creates a sudoers rule (`/etc/sudoers.d/raphael-tts-train`) granting `maynard` passwordless `systemctl` control over `gpt-sovits-backend` and `raphael-tts` only.
- Installs a `oneshot` systemd service (`raphael-tts-nightly-train.service`) that runs the optimizer using the GPT-SoVITS venv at `/opt/gpt-sovits/venv`, with `LD_LIBRARY_PATH` set for CUDA 12.6 libraries.
- Activates a daily timer at **03:00 AM** via `raphael-tts-nightly-train.timer`.

## Deployment & Wiring

### Ports & Endpoints

| Service | Port | Endpoint Path |
|---|---|---|
| Faster-Whisper (STT) | `8001` | `/v1/audio/transcriptions` |
| Kokoro TTS | `8880` | `/v1/audio/speech` |
| Kokoro Health | `8880` | `/health` |

### Systemd Services

| Unit | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `orin-nano`, `agx-orin` | long-running | manual/boot |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | 03:00 timer |
| `gpt-sovits-backend` | `orin-nano` | long-running | manual/boot |

### Key Ansible Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper TTS on Ubuntu |
| `deploy_raphael_tts_alpine.yml

---
*Curated by Raphael from Git + RAG on 2026-12-16 10:05 PM EST.*
