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

- **Model path:** `kokoro-v1.0.onnx` — the quantized Kokoro-82M ONNX graph
- **Voices path:** `voices-v1.0.bin` — pre-trained voice embeddings
- **DSP config:** `raphael_dsp.json` — custom post-processing (EQ, normalization, etc.)

The `get_engine()` function instantiates `Kokoro(MODEL_PATH, VOICES_PATH)` on first call. `get_dsp()` loads the JSON DSP config. The `apply_raphael_dsp()` function takes raw numpy audio and sample rate, applies the DSP chain, and returns encoded audio bytes. The endpoint is exposed at `TTS_URL` (`http://orin-nano:8880/v1/audio/speech`).

### STT — Faster-Whisper

Faster-Whisper runs on `orin-nano` port `8001`, exposing an OpenAI-compatible `/v1/audio/transcriptions` endpoint. The URL is configured via the `STT_URL` environment variable in `config.py`, defaulting to `http://orin-nano.home:8001/v1/audio/transcriptions`.

### Legacy Piper TTS

The original Piper deployment used `en_US-amy-medium` as the base voice. Two Ansible playbooks handled deployment:

- **`deploy_raphael_tts_ubuntu.yml`** — targets Ubuntu nodes (e.g., `thinkpad-p53`). Installs `onnxruntime-gpu` in a venv at `/opt/piper`, downloads the ONNX model and config, and deploys a `server.py` that runs a `ThreadingHTTPServer` with CUDA execution provider.
- **`deploy_raphael_tts_alpine.yml`** — targets Alpine-based worker nodes (e.g., `worker-01`). Uses `apk` packages (`py3-onnxruntime`, `py3-numpy`, `espeak-ng`) for zero-compilation deployment.

Both playbooks create the directory structure under `/opt/raphael-tts` with subdirectories for `models`, `refs`, `output`, and `scripts`.

### Voice Fine-Tuning & Export

The `migrate-raphael-voice.yml` playbook handles the full voice migration pipeline:

1. **Export** — finds the latest PyTorch Lightning `.ckpt` on `thinkpad-p53`, exports it to `raphael.onnx` via `piper.train.export_onnx`
2. **Deploy** — copies `raphael.onnx` + `raphael.onnx.json` to `agx-orin` at `/opt/raphael-multimodal/tts/voices/`, restarts `raphael-tts`, and verifies health at `http://localhost:8880/health`
3. **Retire** — stops and disables legacy `raphael-tts` on `thinkpad-p53` and `worker-01`

### GPT-SoVITS Nightly Training

The `nightly-tts-train.yml` playbook configures autonomous voice optimization on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`
- Creates a sudoers rule at `/etc/sudoers.d/raphael-tts-train` allowing `maynard` passwordless control of `gpt-sovits-backend` and `raphael-tts` services only
- Installs a `oneshot` systemd service (`raphael-tts-nightly-train.service`) with CUDA library paths for GPT-SoVITS
- Activates a daily timer at **03:00 AM** via `raphael-tts-nightly-train.timer`

## Deployment & Wiring

### Ports & Endpoints

| Service | Port | Endpoint | Host |
|---|---|---|---|
| Faster-Whisper STT | `8001` | `/v1/audio/transcriptions` | `orin-nano` |
| Kokoro TTS | `8880` | `/v1/audio/speech` | `orin-nano` |
| Piper TTS (legacy) | `8880` | `/health` | `agx-orin` |

### Environment Variables (config.py)

| Variable | Default |
|---|---|
| `STT_URL` | `http://orin-nano.home:8001/v1/audio/transcriptions` |
| `TTS_URL` | `http://orin-nano.home:8880/v1/audio/speech` |

### Systemd Services

| Unit | Type | Host | Trigger |
|---|---|---|---|
| `raphael-tts` | long-running | `orin-nano`, `agx-orin` | Manual/Ansible |
| `raphael-tts-nightly-train` | oneshot | `orin-nano` | Timer (03:00 daily) |
| `gpt-sovits-backend` | long-running | `orin-nano` | Controlled by optimizer |

### Key Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper TTS server |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Legacy Alpine Piper TTS |
| `migrate-raphael-voice.yml` | `thinkpad-p53`, `agx-orin`, `worker-01` | Export & deploy fine-tuned voice |
| `nightly-t

---
*Curated by Raphael from Git + RAG on 2026-12-14 07:52 PM EST.*
