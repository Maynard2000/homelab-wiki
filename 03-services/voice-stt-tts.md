# Service Deep-Dive: Speech-to-Text (STT) & Text-to-Speech (TTS)

## Purpose & Architecture

The homelab's voice pipeline gives Raphael the ability to **listen** (STT) and **speak** (TTS). Both capabilities run on the Orin Nano (`orin-nano` / `192.168.1.116`), which has the CUDA-accelerated ARM GPU needed for real-time inference. The architecture spans three TTS engines that have evolved over time, plus a single STT service:

| Service | Engine | Port | Host |
|---|---|---|---|
| STT | Faster-Whisper | `8001` | `orin-nano` (`192.168.1.116`) |
| TTS (primary) | Kokoro-82M ONNX | `8880` | `orin-nano` (`192.168.1.116`) |
| TTS (legacy) | Piper ONNX | `8880` | `agx-orin` |
| TTS (training) | GPT-SoVITS | — | `orin-nano` (`192.168.1.116`) |

The **Kokoro-82M** sidecar is the current production TTS engine. It's a FastAPI app that loads a quantized ONNX model (`kokoro-v1.0.onnx`) with a voices binary (`voices-v1.0.bin`) and applies custom DSP post-processing via `raphael_dsp.json` before returning audio bytes. The engine and DSP config are lazily loaded on first request to minimize startup time.

**Faster-Whisper** handles STT at `STT_URL` (`http://orin-nano:8001/v1/audio/transcriptions`), exposing an OpenAI-compatible transcription endpoint.

The **voice evolution** tells the story: the lab started with **Piper** (a lightweight ONNX TTS using `en_US-amy-medium`), fine-tuned a custom "Raphael" voice via PyTorch Lightning on the ThinkPad P53, exported it to ONNX, and deployed it to the AGX Orin. That legacy service has since been superseded by Kokoro-82M on the Orin Nano, with **GPT-SoVITS** running nightly autonomous training to further refine voice quality.

## Configuration & Components

### Kokoro TTS Sidecar (Primary)

The Kokoro server lives at `/opt/raphael-multimodal/tts/` on `orin-nano`. Key files:

| File | Purpose |
|---|---|
| `kokoro-v1.0.onnx` | Quantized Kokoro-82M model weights |
| `voices-v1.0.bin` | Pre-built voice embeddings |
| `raphael_dsp.json` | Custom DSP post-processing config |

The FastAPI app uses two lazy-loaded globals: `_kokoro` (the `Kokoro` engine instance) and `_dsp` (the DSP config dict). On the first request to `/v1/audio/speech`, `get_engine()` instantiates `Kokoro(MODEL_PATH, VOICES_PATH)` and `get_dsp()` reads the JSON config. The `apply_raphael_dsp()` function then post-processes the raw audio array before encoding it to bytes. This lazy pattern keeps cold-start fast and avoids loading ~300 MB of model weights until actually needed.

The endpoint is exposed at `TTS_URL` (`http://orin-nano:8880/v1/audio/speech`), following the OpenAI TTS API shape so Raphael's core code can call it interchangeably.

### Faster-Whisper STT

Faster-Whisper runs on `orin-nano` at port `8001`, exposing `/v1/audio/transcriptions`. The URL is configured via the `STT_URL` environment variable in `config.py`, defaulting to `http://192.168.1.116:8001/v1/audio/transcriptions`. It accepts audio input and returns transcribed text, completing the "listen" half of the voice loop.

### Legacy Piper TTS (Historical)

Two Ansible playbooks deployed Piper-based TTS:

- **`deploy_raphael_tts_ubuntu.yml`** — targets Ubuntu nodes (e.g., `thinkpad-p53`). Installs `onnxruntime-gpu` in a venv at `/opt/piper/venv`, downloads the `en_US-amy-medium` ONNX model and config, then deploys a `server.py` that runs an `ort.InferenceSession` with `CUDAExecutionProvider`. It uses `espeak-ng` for phoneme ID mapping and serves audio via a `ThreadingHTTPServer`.

- **`deploy_raphael_tts_alpine.yml`** — targets Alpine-based worker nodes (e.g., `worker-01`). Uses `apk` packages (`py3-onnxruntime`, `py3-numpy`, `espeak-ng`) for zero-compilation deployment. Also includes a reference audio extraction script (`extract_ref.sh`) that pulls a clip from YouTube via `yt-dlp` and normalizes it with `ffmpeg` (highpass/lowpass filtering, loudness normalization to −16 LUFS).

- **`migrate-raphael-voice.yml`** — the three-phase migration playbook. Phase 1 exports the latest PyTorch Lightning checkpoint from `thinkpad-p53` to `raphael.onnx` via `piper.train.export_onnx`. Phase 2 copies the ONNX model to `agx-orin` at `/opt/raphael-multimodal/tts/voices/` and restarts the `raphael-tts` systemd service, then verifies health at `http://localhost:8880/health`. Phase 3 retires the legacy service on `worker-01`.

### GPT-SoVITS Nightly Training

The **`nightly-tts-train.yml`** playbook configures autonomous voice optimization on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`
- Creates a sudoers rule (`/etc/sudoers.d/raphael-tts-train`) allowing user `maynard` to start/stop/restart `gpt-sovits-backend` and `raphael-tts` without a password
- Installs a `oneshot` systemd service (`raphael-tts-nightly-train.service`) that runs the optimizer script with CUDA library paths pointing to the GPT-SoVITS venv at `/opt/gpt-sovits/venv`
- Activates a daily timer at **03:00 AM** via `raphael-tts-nightly-train.timer`

The `LD_LIBRARY_PATH` is explicitly set to include NVIDIA CUDA shared libraries (`cudss`, `cusparselt`) and the system CUDA 12.6 paths for aarch64.

## Deployment & Wiring

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8001` | Faster-Whisper STT | HTTP (OpenAI-compat) |
| `8880` | Kokoro TTS / legacy Piper | HTTP (OpenAI-compat) |

### Systemd Services on `orin-nano`

| Unit | Type | Trigger |
|---|---|---|
| `raphael-tts` | long-running | Manual / boot |
| `gpt-sovits-backend` | long-running | Manual / boot |
| `raphael-tts-nightly-train.service` | oneshot | Timer (03:00 daily) |
| `raphael-tts-nightly-train.timer` | timer | Persistent |

### Environment Variables (from `config.py`)

| Variable | Default |
|---|---|
| `STT_URL` | `http://192.168.1.116:8001/v1/audio/transcriptions` |
| `TTS_URL` | `http://19

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 04:32 AM EST.*
