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

- **`MODEL_PATH`** → `kokoro-v1.0.onnx` — the quantized Kokoro-82M model
- **`VOICES_PATH`** → `voices-v1.0.bin` — pre-built voice embeddings
- **`DSP_PATH`** → `raphael_dsp.json` — custom post-processing config (EQ, compression, normalization)

The `get_engine()` and `get_dsp()` functions use module-level singletons (`_kokoro`, `_dsp`) initialized on first call. The `apply_raphael_dsp()` function takes raw audio numpy arrays and the sample rate, applies the DSP chain, and returns encoded audio bytes.

The TTS endpoint is exposed at `TTS_URL` (`http://orin-nano:8880/v1/audio/speech`), following the OpenAI-compatible speech API convention.

### Legacy Piper TTS (Historical)

Two Ansible playbooks deployed Piper across the lab:

- **`deploy_raphael_tts_ubuntu.yml`** — targets Ubuntu nodes (default: `thinkpad-p53`). Installs `onnxruntime-gpu` in a venv at `/opt/piper/venv`, downloads `en_US-amy-medium.onnx` + `.json` to `/opt/piper/voices/`, and deploys a `ThreadingHTTPServer`-based Python server (`server.py`) that uses `espeak-ng` for phoneme ID mapping and CUDAExecutionProvider for GPU inference.
- **`deploy_raphael_tts_alpine.yml`** — targets Alpine-based worker nodes (default: `worker-01`). Uses `apk` packages (`py3-onnxruntime`, `py3-numpy`, `espeak-ng`) for zero-compilation deployment to `/opt/raphael-tts`. Also deploys a reference audio extractor script (`extract_ref.sh`) that pulls a YouTube clip via `yt-dlp`, normalizes it with `ffmpeg` (highpass 120 Hz, lowpass 8 kHz, loudnorm to −16 LUFS), and saves it as `raphael_ref_predator.wav`.

### Voice Fine-Tuning & Migration

The **`migrate-raphael-voice.yml`** playbook handles the full voice lifecycle:

1. **Export** — finds the latest PyTorch Lightning `.ckpt` on `thinkpad-p53`, exports it to `raphael.onnx` via `piper.train.export_onnx`, and fetches the artifacts to `ai-master` staging.
2. **Deploy** — copies `raphael.onnx` + `raphael.onnx.json` to `agx-orin` at `/opt/raphael-multimodal/tts/voices`, restarts `raphael-tts`, and verifies health at `http://localhost:8880/health`.
3. **Retire** — stops and disables legacy `raphael-tts` on `thinkpad-p53` and `worker-01`.

### GPT-SoVITS Nightly Training

The **`nightly-tts-train.yml`** playbook configures autonomous voice optimization on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`
- Creates a sudoers rule (`/etc/sudoers.d/raphael-tts-train`) allowing `maynard` to start/stop/restart `gpt-sovits-backend` and `raphael-tts` without password
- Installs a **systemd oneshot service** (`raphael-tts-nightly-train.service`) with `LD_LIBRARY_PATH` pointing to CUDA 12.6 and GPT-SoVITS venv libraries
- Activates a **daily timer** at 03:00 AM via `raphael-tts-nightly-train.timer`

## Deployment & Wiring

### Ports & Endpoints

| Endpoint | URL | Protocol |
|---|---|---|
| STT transcription | `orin-nano:8001` | OpenAI `/v1/audio/transcriptions` |
| TTS synthesis | `orin-nano:8880` | OpenAI `/v1/audio/speech` |
| TTS health check | `localhost:8880/health` | HTTP GET |

### Systemd Services

| Unit | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `orin-nano`, `agx-orin` | long-running | Manual/boot |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | Timer 03:00 |
| `raphael-tts-nightly-train.timer` | `orin-nano` | timer | Daily |
| `gpt-sovits-backend` | `orin-nano` | long-running | Managed by optimizer |

### Key Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper + GPU server |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Legacy Piper (Alpine) |
| `migrate-raphael-voice.yml` | P53 → AGX Orin | Export & deploy fine-tuned voice |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS nightly optimizer |
| `deploy-orin-kokoro.yml` | `orin-nano` | Kokoro-82M sidecar deploy |

---
*Curated by Raphael from Git + RAG on 2026-12-15 06:21 PM EST.*
