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

Model artifacts are stored under the `kokoro_dir` variable (resolved at deploy time via `deploy-orin-kokoro.yml`):

| File | Purpose |
|---|---|
| `kokoro-v1.0.onnx` | Quantized Kokoro-82M model |
| `voices-v1.0.bin` | Voice embedding binary |
| `raphael_dsp.json` | Custom DSP post-processing config |

### STT Endpoint

Configured via `config.py`:

```
STT_URL = http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions
TTS_URL = http://{ORIN_NANO_HOST}:8880/v1/audio/speech
```

Both resolve to `orin-nano.home` by default. The STT endpoint follows the OpenAI Whisper API contract, making it a drop-in replacement for any client expecting `/v1/audio/transcriptions`.

### Legacy Piper TTS

The original Piper deployment used `en_US-amy-medium` as a base voice. Two Ansible playbooks handle its lifecycle:

- **`deploy_raphael_tts_ubuntu.yml`** — targets Ubuntu nodes (default: `thinkpad-p53`). Installs `onnxruntime-gpu` in a venv at `/opt/piper/venv`, downloads the ONNX model to `/opt/piper/voices/`, and deploys a `ThreadingHTTPServer`-based `server.py` that runs inference via `CUDAExecutionProvider` with CPU fallback.
- **`deploy_raphael_tts_alpine.yml`** — targets Alpine-based worker nodes (default: `worker-01`). Uses `apk` packages (`py3-onnxruntime`, `py3-numpy`, `espeak-ng`) for zero-compilation deployment to `/opt/raphael-tts`.

Both playbooks also deploy a **reference audio extractor** script (`extract_ref.sh`) that uses `yt-dlp` and `ffmpeg` to pull a clean 22050 Hz mono WAV clip from a YouTube source, applying highpass/lowpass filtering and loudness normalization.

### Voice Fine-Tuning & Migration

The `migrate-raphael-voice.yml` playbook orchestrates the full voice migration pipeline:

1. **Export** — finds the latest PyTorch Lightning `.ckpt` on `thinkpad-p53`, exports it to `raphael.onnx` via `piper.train.export_onnx`.
2. **Deploy** — copies `raphael.onnx` + `raphael.onnx.json` to `agx-orin` at `/opt/raphael-multimodal/tts/voices/`, restarts `raphael-tts`, and verifies health at `http://localhost:8880/health`.
3. **Retire** — stops and disables legacy `raphael-tts` on `thinkpad-p53` and `worker-01`.

### Nightly GPT-SoVITS Training

The `nightly-tts-train.yml` playbook configures autonomous voice optimization on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`.
- Creates a sudoers rule (`/etc/sudoers.d/raphael-tts-train`) granting `maynard` passwordless `systemctl` control over `gpt-sovits-backend` and `raphael-tts` only.
- Installs a **oneshot** systemd service (`raphael-tts-nightly-train.service`) with CUDA library paths pointing to the GPT-SoVITS venv and CUDA 12.6.
- Activates a **daily timer** at 03:00 AM via `raphael-tts-nightly-train.timer`.

## Deployment & Wiring

### Ports & URLs

| Service | Port | URL Path |
|---|---|---|
| Faster-Whisper STT | `8001` | `/v1/audio/transcriptions` |
| Kokoro TTS | `8880` | `/v1/audio/speech` |
| Kokoro Health | `8880` | `/health` |

### Systemd Services

| Unit | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `orin-nano`, `agx-orin` | long-running | manual/boot |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | 03:00 timer |
| `gpt-sovits-backend` | `orin-nano` | long-running | manual/boot |

### Key Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-kokoro.yml` | `orin-nano` | Deploy Kokoro-82M sidecar |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper TTS (Ubuntu) |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Legacy Piper TTS (Alpine) |
| `migrate-raphael-voice.yml` |

---
*Curated by Raphael from Git + RAG on 2026-12-19 02:59 AM EST.*
