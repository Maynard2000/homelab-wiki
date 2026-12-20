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

- **Model path:** `kokoro-v1.0.onnx` — the quantized Kokoro-82M ONNX graph.
- **Voices path:** `voices-v1.0.bin` — pre-trained voice embeddings.
- **DSP config:** `raphael_dsp.json` — custom post-processing parameters (EQ, normalization, etc.).
- **Engine init:** `get_engine()` instantiates `Kokoro(MODEL_PATH, VOICES_PATH)` on first call; `get_dsp()` loads the JSON config on first call. Both use module-level globals (`_kokoro`, `_dsp`) to avoid redundant I/O.
- **DSP application:** `apply_raphael_dsp(audio, sr)` takes raw numpy audio and the sample rate, applies the Raphael-specific DSP chain, and returns processed audio bytes.

The service is exposed at `TTS_URL` (`http://orin-nano:8880/v1/audio/speech`), following the OpenAI TTS API convention.

### Faster-Whisper STT

Faster-Whisper runs on `orin-nano` port `8001`, exposing `STT_URL` at `/v1/audio/transcriptions`. It accepts audio input and returns transcribed text via an OpenAI-compatible API surface.

### Legacy Piper TTS (Historical)

The original TTS pipeline deployed via two Ansible playbooks:

- **`deploy_raphael_tts_ubuntu.yml`** — targets Ubuntu compute nodes (e.g., `thinkpad-p53`). Installs `onnxruntime-gpu`, `espeak-ng`, `ffmpeg`, and `yt-dlp` via apt. Creates a Python venv at `/opt/piper/venv`, downloads the `en_US-amy-medium` ONNX model and config, and deploys a `server.py` that uses `ort.InferenceSession` with `CUDAExecutionProvider` for GPU-accelerated synthesis. Phonemization is handled by `espeak-ng --ipa=3`.

- **`deploy_raphael_tts_alpine.yml`** — targets Alpine-based worker nodes (e.g., `worker-01`). Uses `apk` for zero-compilation native packages (`py3-onnxruntime`, `py3-numpy`, `espeak-ng`). Deploys to `/opt/raphael-tts` with a reference audio extraction script (`extract_ref.sh`) that pulls a YouTube clip via `yt-dlp`, applies highpass/lowpass filtering and loudness normalization via `ffmpeg`, and saves a clean reference WAV.

### Voice Fine-Tuning & Migration

The **`migrate-raphael-voice.yml`** playbook orchestrates the full voice migration:

1. **Export on `thinkpad-p53`:** Finds the latest PyTorch Lightning `.ckpt` checkpoint, exports it to `raphael.onnx` via `piper.train.export_onnx`, copies the config JSON alongside it, and fetches both artifacts to the Ansible control node.
2. **Deploy to `agx-orin`:** Copies `raphael.onnx` and `raphael.onnx.json` to `/opt/raphael-multimodal/tts/voices`, restarts the `raphael-tts` systemd service, and verifies health at `http://localhost:8880/health`.
3. **Retire legacy:** Stops and disables `raphael-tts` on `thinkpad-p53` and `worker-01`.

### Nightly GPT-SoVITS Training

The **`nightly-tts-train.yml`** playbook configures autonomous voice optimization on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage`.
- Creates a sudoers rule (`/etc/sudoers.d/raphael-tts-train`) granting `maynard` passwordless `systemctl` control over `gpt-sovits-backend` and `raphael-tts` only.
- Installs a `oneshot` systemd service (`raphael-tts-nightly-train.service`) with CUDA library paths configured via `LD_LIBRARY_PATH` for cuDSS, cuSPARSELt, and CUDA 12.6.
- Activates a daily timer at **03:00 AM** via `raphael-tts-nightly-train.timer`.

## Deployment & Wiring

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8001` | Faster-Whisper STT | HTTP (OpenAI-compat) |
| `8880` | Kokoro TTS / Piper TTS | HTTP (OpenAI-compat) |

### Key Paths

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/tts` | Kokoro sidecar root |
| `/opt/piper` | Legacy Piper venv & models |
| `/opt/raphael-tts` | Alpine TTS & scripts |
| `/opt/raphael-tts-dataset/train_sage` | GPT-SoVITS training |
| `/opt/gpt-sovits/venv` | GPT-SoVITS Python venv |

### Systemd Units

| Unit | Type | Host | Trigger |
|---|---|---|---|
| `raphael-tts` | service | `orin-nano`, `agx-orin` | Manual/boot |
| `raphael-tts-nightly-train` | oneshot | `orin-nano` | Timer 03:00 |
| `raphael-tts-nightly-train.timer` | timer | `orin-nano

---
*Curated by Raphael from Git + RAG on 2026-12-19 10:41 PM EST.*
