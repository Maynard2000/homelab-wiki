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

- **Model path**: `kokoro-v1.0.onnx` — the quantized Kokoro-82M ONNX graph.
- **Voices path**: `voices-v1.0.bin` — pre-trained voice embeddings.
- **DSP config**: `raphael_dsp.json` — custom post-processing parameters (EQ, normalization, etc.).

On first request, `get_engine()` instantiates a `Kokoro` object from `kokoro_onnx`, and `get_dsp()` loads the JSON config. The `apply_raphael_dsp()` function takes raw NumPy audio arrays and the sample rate, applies the DSP chain, and returns encoded audio bytes. This lazy pattern avoids blocking systemd startup on model loading.

The TTS endpoint is exposed at `TTS_URL` (`http://orin-nano:8880/v1/audio/speech`), following the OpenAI-compatible speech API convention.

### STT — Faster-Whisper

Faster-Whisper runs on `orin-nano` port `8001`, exposing `/v1/audio/transcriptions`. It accepts audio uploads and returns transcribed text. The endpoint is configured via the `STT_URL` environment variable in `config.py`, defaulting to `http://orin-nano.home:8001/v1/audio/transcriptions`.

### Legacy Piper TTS (Historical)

The original TTS stack used **Piper** with the `en_US-amy-medium` voice model. Deployment playbooks exist for both Ubuntu (`deploy_raphael_tts_ubuntu.yml`) and Alpine (`deploy_raphael_tts_alpine.yml`):

- **Ubuntu (ThinkPad P53)**: Installed `onnxruntime-gpu` in a venv at `/opt/piper`, downloaded the ONNX model to `/opt/piper/voices/`, and deployed a `server.py` HTTP server using `ThreadingHTTPServer` with CUDA execution provider fallback to CPU.
- **Alpine (worker-01)**: Used native `apk` packages (`py3-onnxruntime`, `py3-numpy`, `espeak-ng`) for zero-compilation deployment at `/opt/raphael-tts`.

Both playbooks also deployed an `extract_ref.sh` script that used `yt-dlp` and `ffmpeg` to pull reference audio clips for voice cloning experiments.

### Voice Fine-Tuning & Migration

The `migrate-raphael-voice.yml` playbook documents the full voice migration pipeline:

1. **Export** — Finds the latest PyTorch Lightning checkpoint on `thinkpad-p53`, exports it to `raphael.onnx` via `piper.train.export_onnx`, and fetches the artifacts to the control node.
2. **Deploy** — Copies `raphael.onnx` and `raphael.onnx.json` to `agx-orin` at `/opt/raphael-multimodal/tts/voices/`, restarts the `raphael-tts` systemd service, and verifies health at `http://localhost:8880/health`.
3. **Retire** — Stops and disables legacy `raphael-tts` services on `thinkpad-p53` and `worker-01`.

### Nightly GPT-SoVITS Training

The `nightly-tts-train.yml` playbook configures autonomous voice optimization on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`.
- Creates a systemd oneshot service (`raphael-tts-nightly-train.service`) running as user `maynard` with CUDA library paths configured for GPT-SoVITS.
- Grants passwordless `sudo` for only `gpt-sovits-backend` and `raphael-tts` systemctl commands via `/etc/sudoers.d/raphael-tts-train`.
- Activates a daily timer at **03:00 AM** to trigger training runs.

## Deployment & Wiring

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8001` | Faster-Whisper STT | HTTP REST |
| `8880` | Kokoro TTS (primary) | HTTP REST |

### Systemd Services

| Unit | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `orin-nano` | long-running | Boot |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | 03:00 timer |
| `gpt-sovits-backend` | `orin-nano` | long-running | Boot |

### Key Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-kokoro.yml` | `orin-nano` | Deploy Kokoro sidecar |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS nightly training |
| `migrate-raphael-voice.yml` | `thinkpad-p53`, `agx-orin` | Voice export & migration |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper (Ubuntu) |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Legacy Piper (Alpine) |

### Environment Variables

From `config.py`, the two voice-related variables are:

- `STT_URL` — defaults to `http://orin-nano.home:8001/v1/audio/transcriptions`
- `TTS_URL

---
*Curated by Raphael from Git + RAG on 2026-12-20 11:53 AM EST.*
