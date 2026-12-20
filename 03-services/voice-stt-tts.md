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
- **DSP config**: `raphael_dsp.json` — custom post-processing (EQ, normalization, etc.) applied to raw audio output.

The `get_engine()` function instantiates `Kokoro(MODEL_PATH, VOICES_PATH)` on first call. The `get_dsp()` function loads the JSON DSP config. The `apply_raphael_dsp(audio, sr)` function applies the DSP chain to the raw numpy audio array before encoding to bytes. This lazy pattern keeps cold-start fast and avoids holding GPU memory until the first synthesis request.

The TTS endpoint is exposed at `TTS_URL` (`http://orin-nano:8880/v1/audio/speech`), configured in `config.py`.

### STT — Faster-Whisper

Faster-Whisper runs on `orin-nano` port `8001`, exposing an OpenAI-compatible `/v1/audio/transcriptions` endpoint. The URL is set via `STT_URL` in `config.py`, defaulting to `http://orin-nano.home:8001/v1/audio/transcriptions`.

### Legacy Piper TTS (Historical)

Two Ansible playbooks deployed Piper TTS across the fleet:

- **`deploy_raphael_tts_ubuntu.yml`** — targets Ubuntu compute nodes (e.g., `thinkpad-p53`). Installs `onnxruntime-gpu`, downloads `en_US-amy-medium.onnx`, and deploys a `ThreadingHTTPServer`-based Python server at `/opt/piper/server.py` using CUDA execution provider.
- **`deploy_raphael_tts_alpine.yml`** — targets Alpine-based worker nodes (e.g., `worker-01`). Uses `apk` packages (`py3-onnxruntime`, `py3-numpy`, `espeak-ng`) for zero-compilation deployment to `/opt/raphael-tts`.

Both deploy to `/opt/raphael-tts` with subdirectories for `models`, `refs`, `output`, and `scripts`. The Alpine variant also includes a YouTube reference audio extractor script (`extract_ref.sh`) that pulls a specific clip via `yt-dlp` and normalizes it with `ffmpeg`.

### Voice Migration Playbook (`migrate-raphael-voice.yml`)

This three-stage playbook handles the full voice lifecycle:

1. **Export on `thinkpad-p53`**: Finds the latest PyTorch Lightning `.ckpt` checkpoint, exports it to `raphael.onnx` via `piper.train.export_onnx`, and fetches the artifacts to the control node.
2. **Deploy to `agx-orin`**: Copies `raphael.onnx` and `raphael.onnx.json` to `/opt/raphael-multimodal/tts/voices`, restarts the `raphael-tts` systemd service, and verifies health at `http://localhost:8880/health`.
3. **Retire on `worker-01`**: Stops and disables the legacy `raphael-tts` service.

### Nightly GPT-SoVITS Training (`nightly-tts-train.yml`)

Deploys an autonomous voice optimizer to `orin-nano`:

- **Script**: `autonomous_voice_optimizer.py` deployed to `/opt/raphael-tts-dataset/train_sage/`.
- **Virtualenv**: `/opt/gpt-sovits/venv` with CUDA library paths set via `LD_LIBRARY_PATH`.
- **Sudoers**: Grants `maynard` passwordless `systemctl` control for `gpt-sovits-backend` and `raphael-tts` services only.
- **Systemd**: `raphael-tts-nightly-train.service` (oneshot type) triggered by a daily timer at **03:00 AM**.

## Deployment & Wiring

### Service Endpoints

| Variable | Default URL | Purpose |
|---|---|---|
| `STT_URL` | `http://orin-nano:8001/v1/audio/transcriptions` | Whisper STT |
| `TTS_URL` | `http://orin-nano:8880/v1/audio/speech` | Kokoro TTS |

### Systemd Services

| Service | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `orin-nano` | long-running | Manual/boot |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | 03:00 timer |
| `gpt-sovits-backend` | `orin-nano` | long-running | Manual/boot |

### Key Playbooks

| Playbook | Target | Role |
|---|---|---|
| `deploy-orin-kokoro.yml` | `orin-nano` | Deploy Kokoro sidecar |
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` | Migrate services to Orin Nano |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper (Ubuntu) |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Legacy Piper (Alpine) |
| `migrate-raphael-voice.yml` | Multi-host | Export & deploy fine-tuned voice |
| `nightly-tts-train.yml` | `orin-nano` | G

---
*Curated by Raphael from Git + RAG on 2026-12-20 01:12 AM EST.*
