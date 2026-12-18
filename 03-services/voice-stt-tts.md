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
- **`apply_raphael_dsp(audio, sr)`** — applies the DSP configuration (equalization, normalization, etc.) to the raw numpy audio array before encoding to bytes.

Model paths are templated via Ansible (`{{ kokoro_dir }}`), resolving to `/opt/raphael-multimodal/tts` on the Orin Nano. The service exposes:

| Endpoint | Method | Purpose |
|---|---|---|
| `/v1/audio/speech` | POST | Synthesize speech from text |
| `/health` | GET | Health check (used by deploy playbooks) |

The `TTS_URL` in `config.py` defaults to `http://orin-nano.home:8880/v1/audio/speech`.

### Legacy Piper TTS (Ubuntu & Alpine)

Two deployment playbooks cover the original Piper stack:

- **`deploy_raphael_tts_ubuntu.yml`** — targets `thinkpad-p53`. Creates a Python venv at `/opt/piper/venv` with `onnxruntime-gpu`, downloads the `en_US-amy-medium` ONNX model, and deploys a `server.py` that uses `espeak-ng` for phoneme ID mapping and CUDA-accelerated ONNX inference.
- **`deploy_raphael_tts_alpine.yml`** — targets `worker-01` (Alpine Linux). Uses `apk` packages (`py3-onnxruntime`, `py3-numpy`, `espeak-ng`) for zero-compilation deployment. Includes a reference audio extractor script (`extract_ref.sh`) that pulls a YouTube clip via `yt-dlp`, normalizes it with `ffmpeg` (highpass 120 Hz, lowpass 8 kHz, loudnorm to −16 LUFS), and saves it as `raphael_ref_predator.wav`.

Both playbooks deploy to `/opt/raphael-tts` with subdirectories for `models`, `refs`, `output`, and `scripts`.

### Voice Migration & Fine-Tuning

The **`migrate-raphael-voice.yml`** playbook orchestrates a three-host pipeline:

1. **thinkpad-p53** — finds the latest PyTorch Lightning `.ckpt` checkpoint, exports it to `raphael.onnx` via `piper.train.export_onnx`, and fetches the artifacts to the Ansible control node.
2. **agx-orin** — receives `raphael.onnx` + `raphael.onnx.json` into `/opt/raphael-multimodal/tts/voices`, restarts `raphael-tts`, and verifies health at `localhost:8880/health`.
3. **worker-01** — stops and disables the legacy `raphael-tts` service (cleanup).

### Nightly GPT-SoVITS Training

The **`nightly-tts-train.yml`** playbook configures autonomous voice optimization on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage`.
- Creates a sudoers rule (`/etc/sudoers.d/raphael-tts-train`) allowing `maynard` to start/stop/restart `gpt-sovits-backend` and `raphael-tts` without a password.
- Installs a `Type=oneshot` systemd service (`raphael-tts-nightly-train.service`) with CUDA library paths pointing to the GPT-SoVITS venv and CUDA 12.6.
- Activates a daily **03:00 AM** timer (`raphael-tts-nightly-train.timer`).

## Deployment & Wiring

### Ports & URLs

| Service | Port | URL Pattern |
|---|---|---|
| Faster-Whisper STT | `8001` | `http://orin-nano:8001/v1/audio/transcriptions` |
| Kokoro TTS | `8880` | `http://orin-nano:8880/v1/audio/speech` |
| Legacy Piper TTS | `8880` | `http://agx-orin:8880` (health: `/health`) |

### Systemd Units

| Unit | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `agx-orin` | long-running | Manual / restart |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | Timer (03:00 daily) |
| `gpt-sovits-backend` | `orin-nano` | long-running | Managed by optimizer |

### Key Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Original Piper TTS + venv |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Alpine-native Piper TTS |
| `migrate-raphael-voice.yml` | 3 hosts | Export fine-tuned ONNX, deploy to AGX Orin |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS nightly training |
| `deploy-orin-kokoro.yml

---
*Curated by Raphael from Git + RAG on 2026-12-18 04:55 AM EST.*
