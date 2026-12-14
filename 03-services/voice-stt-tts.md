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

- **`MODEL_PATH`** — `/opt/raphael-multimodal/tts/kokoro-v1.0.onnx`
- **`VOICES_PATH`** — `/opt/raphael-multimodal/tts/voices-v1.0.bin`
- **`DSP_PATH`** — `/opt/raphael-multimodal/tts/raphael_dsp.json`

Two module-level globals (`_kokoro`, `_dsp`) start as `None`. The `get_engine()` function instantiates `Kokoro(MODEL_PATH, VOICES_PATH)` on first call; `get_dsp()` reads and caches the JSON DSP config. The `apply_raphael_dsp(audio, sr)` function applies custom signal-processing (EQ, normalization, pacing) to the raw waveform before encoding it to audio bytes.

The endpoint is exposed at `TTS_URL` (`http://orin-nano:8880/v1/audio/speech`), configured in `config.py`.

### Faster-Whisper STT

Faster-Whisper runs on `orin-nano` port `8001`, exposing an OpenAI-compatible `/v1/audio/transcriptions` endpoint. The URL is set via `STT_URL` in `config.py` and defaults to `http://orin-nano.home:8001/v1/audio/transcriptions`.

### Legacy Piper TTS

The original Piper-based TTS used `en_US-amy-medium` as a base voice model. Two deployment playbooks exist:

- **`deploy_raphael_tts_ubuntu.yml`** — targets Ubuntu nodes (e.g., `thinkpad-p53`). Installs `onnxruntime-gpu`, `espeak-ng`, `ffmpeg`, and `yt-dlp` via apt. Creates a Python venv at `/opt/piper/venv`, downloads the ONNX model to `/opt/piper/voices/`, and deploys a `server.py` that uses `CUDAExecutionProvider` for GPU-accelerated inference.
- **`deploy_raphael_tts_alpine.yml`** — targets Alpine-based worker nodes (e.g., `worker-01`). Uses `apk` for native packages (`py3-onnxruntime`, `py3-numpy`, `espeak-ng`) to avoid C++ compilation. Deploys to `/opt/raphael-tts/` with a synthesis wrapper script.

Both playbooks also deploy an **Episode 1 YouTube reference audio extractor** (`extract_ref.sh`) that uses `yt-dlp` and `ffmpeg` to pull a clean reference clip (`raphael_ref_predator.wav`) for voice training.

### Fine-Tuned Raphael Voice Export

The `migrate-raphael-voice.yml` playbook handles the full voice migration pipeline:

1. **Export on `thinkpad-p53`**: Finds the latest PyTorch Lightning `.ckpt` checkpoint, exports it to `raphael.onnx` via `piper.train.export_onnx`, and copies the config JSON alongside it.
2. **Deploy to `agx-orin`**: Copies `raphael.onnx` and `raphael.onnx.json` to `/opt/raphael-multimodal/tts/voices/`, restarts the `raphael-tts` systemd service, and verifies health at `http://localhost:8880/health`.
3. **Retire legacy services**: Stops and disables `raphael-tts` on `thinkpad-p53` and `worker-01`.

### GPT-SoVITS Nightly Training

The `nightly-tts-train.yml` playbook configures autonomous nightly voice optimization on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`.
- Creates a systemd oneshot service (`raphael-tts-nightly-train.service`) running under user `maynard` with CUDA library paths configured via `LD_LIBRARY_PATH`.
- Sets up a timer (`raphael-tts-nightly-train.timer`) for **03:00 AM daily** execution.
- Grants `maynard` passwordless `systemctl` control for `gpt-sovits-backend` and `raphael-tts` services only, via a scoped sudoers drop-in at `/etc/sudoers.d/raphael-tts-train`.

## Deployment & Wiring

### Ports & Endpoints

| Service | Port | Endpoint | Host |
|---|---|---|---|
| Faster-Whisper STT | `8001` | `/v1/audio/transcriptions` | `orin-nano` |
| Kokoro TTS | `8880` | `/v1/audio/speech` | `orin-nano` |
| TTS Health Check | `8880` | `/health` | `agx-orin` |

### Systemd Services

| Unit | Type | Host | Trigger |
|---|---|---|---|
| `raphael-tts` | service | `orin-nano` | manual/boot |
| `raphael-tts-nightly-train` | oneshot | `orin-nano` | timer 03:00 |
| `gpt-sovits-backend` | service | `orin-nano` | manual/boot |

### Key Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-kokoro.yml` | `orin-nano` | Deploy Kokoro-82M sidecar |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper TTS (Ubuntu) |
| `deploy

---
*Curated by Raphael from Git + RAG on 2026-12-14 02:35 PM EST.*
