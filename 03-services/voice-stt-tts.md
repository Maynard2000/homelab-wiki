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
- **`get_dsp()`** — reads `raphael_dsp.json` once, caching in `_dsp`.
- **`apply_raphael_dsp(audio, sr)`** — post-processes raw NumPy audio arrays through the DSP config before encoding to bytes.

Model paths are templated via Ansible (`{{ kokoro_dir }}`), resolving to `/opt/raphael-multimodal/tts` on the Orin Nano. The service listens on port **8880** and exposes a `/v1/audio/speech` endpoint, matching the `TTS_URL` in `config.py`.

### STT Service

Faster-Whisper runs on port **8001** at `STT_URL`. It provides an OpenAI-compatible `/v1/audio/transcriptions` endpoint, allowing any OpenAI SDK client to send audio and receive text.

### Legacy Piper TTS

The original Piper deployment used `en_US-amy-medium` as a base voice. The `deploy_raphael_tts_ubuntu.yml` playbook set up a full pipeline on the ThinkPad P53:

1. Installed `onnxruntime-gpu`, `espeak-ng`, and `ffmpeg` in a Python venv at `/opt/piper`.
2. Downloaded the ONNX model and JSON config to `/opt/piper/voices/`.
3. Deployed a `server.py` HTTP server using `ThreadingHTTPServer` with CUDA execution provider.
4. A synthesis wrapper (`raphael_speak.py`) handled text-to-phoneme conversion via `espeak-ng --ipa=3` piped into ONNX inference.

The Alpine variant (`deploy_raphael_tts_alpine.yml`) deployed a lighter version on `worker-01` using `apk` packages (`py3-onnxruntime`, `py3-numpy`) with no C++ compilation required.

### Voice Fine-Tuning & Export

The `migrate-raphael-voice.yml` playbook orchestrates the full voice migration:

1. **Export on ThinkPad P53** — finds the latest PyTorch Lightning `.ckpt` checkpoint, exports it to `raphael.onnx` via `piper.train.export_onnx`, and copies the config alongside.
2. **Deploy to AGX Orin** — copies `raphael.onnx` and `raphael.onnx.json` to `/opt/raphael-multimodal/tts/voices/`, restarts `raphael-tts`, and verifies health at `http://localhost:8880/health`.
3. **Retire legacy services** — stops and disables `raphael-tts` on both `thinkpad-p53` and `worker-01`.

### Nightly GPT-SoVITS Training

The `nightly-tts-train.yml` playbook configures autonomous voice optimization on the Orin Nano:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`.
- Creates a `Type=oneshot` systemd service (`raphael-tts-nightly-train.service`) with CUDA library paths pointing to the GPT-SoVITS venv at `/opt/gpt-sovits/venv`.
- Grants `maynard` passwordless `systemctl` control for `gpt-sovits-backend` and `raphael-tts` only (scoped via `/etc/sudoers.d/raphael-tts-train`).
- Activates a **03:00 AM daily timer** (`raphael-tts-nightly-train.timer`) to trigger training runs.

## Deployment & Wiring

### Ports & Endpoints

| Service | Port | Endpoint | Host |
|---|---|---|---|
| Faster-Whisper STT | `8001` | `/v1/audio/transcriptions` | `orin-nano` |
| Kokoro TTS | `8880` | `/v1/audio/speech` | `orin-nano` |
| Legacy Piper TTS | `8880` | `/health` | `agx-orin` |

### Systemd Services

| Unit | Type | Host | Trigger |
|---|---|---|---|
| `raphael-tts` | long-running | `agx-orin` | manual/boot |
| `raphael-tts-nightly-train` | oneshot | `orin-nano` | 03:00 timer |
| `gpt-sovits-backend` | long-running | `orin-nano` | manual/boot |

### Key Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Full Piper TTS + training setup |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Lightweight Alpine Piper deploy |
| `migrate-raphael-voice.yml` | P53 → AGX Orin | Export fine-tuned ONNX, retire legacy |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS autonomous training |
| `deploy-orin-kokoro.yml` | `orin-nano` | Kokoro-82M sidecar deployment |

### Config.py Integration

All voice endpoints are resolved through environment variables in `config.py`:

- `STT_URL` → `http://orin-nano.home:8001/v1/audio/trans

---
*Curated by Raphael from Git + RAG on 2026-12-16 08:28 PM EST.*
