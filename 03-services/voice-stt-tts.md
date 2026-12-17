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

Model artifacts are templated via Ansible variables (`{{ kokoro_dir }}`) and deployed by `deploy-orin-kokoro.yml`.

### STT Endpoint

Configured in `config.py` as:

```
STT_URL = http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions
TTS_URL = http://{ORIN_NANO_HOST}:8880/v1/audio/speech
```

Both resolve to `orin-nano.home` by default. The STT service exposes an OpenAI-compatible `/v1/audio/transcriptions` endpoint, making it a drop-in replacement for any client expecting the OpenAI Whisper API format.

### Legacy Piper Pipeline

Two Ansible playbooks handle the original Piper deployment:

- **`deploy_raphael_tts_ubuntu.yml`** — targets Ubuntu nodes (default: `thinkpad-p53`). Installs `onnxruntime-gpu`, `espeak-ng`, `ffmpeg`, and `yt-dlp` via apt. Creates a Python venv at `/opt/piper/venv`, downloads the `en_US-amy-medium` ONNX model, and deploys a `ThreadingHTTPServer`-based TTS server at `/opt/piper/server.py`. The server uses `CUDAExecutionProvider` with CPU fallback and converts text to phoneme IDs via `espeak-ng --ipa=3`.

- **`deploy_raphael_tts_alpine.yml`** — targets Alpine-based worker nodes (default: `worker-01`). Uses `apk` instead of apt, installs `py3-onnxruntime` and `py3-numpy` as system packages (no venv needed), and deploys a standalone `raphael_speak.py` synthesis wrapper. Also includes an `extract_ref.sh` script that pulls a reference audio clip from YouTube via `yt-dlp` and normalizes it with `ffmpeg` (highpass 120 Hz, lowpass 8 kHz, loudness normalization to −16 LUFS).

### Voice Migration Playbook

`migrate-raphael-voice.yml` orchestrates a three-host workflow:

1. **thinkpad-p53** — finds the latest PyTorch Lightning `.ckpt` checkpoint, exports it to `raphael.onnx` via `piper.train.export_onnx`, and fetches the artifacts to the Ansible control node.
2. **agx-orin** — copies `raphael.onnx` and `raphael.onnx.json` to `/opt/raphael-multimodal/tts/voices/`, restarts `raphael-tts`, and verifies health at `http://localhost:8880/health`.
3. **worker-01** — stops and disables the legacy `raphael-tts` systemd service.

### Nightly GPT-SoVITS Training

`nightly-tts-train.yml` deploys an autonomous voice optimizer to `orin-nano`:

- Removes the deprecated `nightly_tts_trainer.py`.
- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`.
- Configures a sudoers rule (`/etc/sudoers.d/raphael-tts-train`) allowing user `maynard` to start/stop/restart `gpt-sovits-backend` and `raphael-tts` without a password.
- Installs a `oneshot` systemd service (`raphael-tts-nightly-train.service`) that runs the optimizer using the GPT-SoVITS venv at `/opt/gpt-sovits/venv`, with `LD_LIBRARY_PATH` pointing to CUDA 12.6 libraries on aarch64.
- Activates a daily timer at **03:00 AM** via `raphael-tts-nightly-train.timer`.

## Deployment & Wiring

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8001` | Faster-Whisper STT | HTTP (OpenAI-compat) |
| `8880` | Kokoro TTS / Piper TTS | HTTP |

### Systemd Units

| Unit | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `orin-nano`, `agx-orin` | long-running | Manual / boot |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | Timer (03:00) |
| `gpt-sovits-backend` | `orin-nano` | long-running | Manual / boot |

### Key Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-kokoro.yml` | `orin-nano` | Deploy Kokoro-82M sidecar |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper + training env |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Legacy Piper (Alpine) |
| `migrate-raphael-voice.yml` | multi-host | Export & deploy fine-tuned voice |
| `nightly-tts-train.yml

---
*Curated by Raphael from Git + RAG on 2026-12-17 09:08 AM EST.*
