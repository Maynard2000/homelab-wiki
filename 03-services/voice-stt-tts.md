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
- **`apply_raphael_dsp(audio, sr)`** — post-processes raw NumPy audio arrays through the DSP config before encoding to bytes.

Model paths are templated via Ansible (`{{ kokoro_dir }}`), resolving to `/opt/raphael-multimodal/tts` at deploy time. The service exposes a `/health` endpoint for readiness checks.

### STT Endpoint

Configured in `config.py` as:

```
STT_URL = http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions
TTS_URL = http://{ORIN_NANO_HOST}:8880/v1/audio/speech
```

Both use the `orin-nano.home` hostname by default, overridable via `.env`.

### Legacy Piper Pipeline

Two Ansible playbooks handle the original Piper deployment:

- **`deploy_raphael_tts_ubuntu.yml`** — targets Ubuntu nodes (default: `thinkpad-p53`). Installs `onnxruntime-gpu`, `espeak-ng`, `ffmpeg`, downloads the `en_US-amy-medium` ONNX model, and deploys a `ThreadingHTTPServer`-based synthesis wrapper at `/opt/piper/server.py`. Uses CUDA execution provider with CPU fallback.
- **`deploy_raphael_tts_alpine.yml`** — targets Alpine-based worker nodes (default: `worker-01`). Uses `apk` packages (`py3-onnxruntime`, `py3-numpy`, `espeak-ng`) for zero-compilation deployment. Includes a reference audio extractor script that pulls a clip from YouTube via `yt-dlp` and normalizes it with `ffmpeg` (highpass 120 Hz, lowpass 8 kHz, loudnorm to −16 LUFS).

### Voice Migration Playbook

`migrate-raphael-voice.yml` orchestrates a three-host workflow:

1. **thinkpad-p53** — finds the latest PyTorch Lightning `.ckpt`, exports it to `raphael.onnx` via `piper.train.export_onnx`, then fetches the artifacts to the control node.
2. **agx-orin** — copies `raphael.onnx` + `raphael.onnx.json` into `/opt/raphael-multimodal/tts/voices`, restarts `raphael-tts`, and verifies health at `localhost:8880/health`.
3. **worker-01** — stops and disables the legacy `raphael-tts` systemd service.

### Nightly GPT-SoVITS Training

`nightly-tts-train.yml` deploys an autonomous voice optimizer to `orin-nano`:

- Script: `/opt/raphael-tts-dataset/train_sage/autonomous_voice_optimizer.py`
- Virtualenv: `/opt/gpt-sovits/venv`
- Systemd unit: `raphael-tts-nightly-train.service` (type `oneshot`)
- Timer: `raphael-tts-nightly-train.timer` fires daily at **03:00**
- Sudoers rule grants `maynard` passwordless control over `gpt-sovits-backend` and `raphael-tts` start/stop/restart only
- `LD_LIBRARY_PATH` includes CUDA 12.6 paths for aarch64 (`cudss`, `cusparselt`, `CUPTI`)

## Deployment & Wiring

| Item | Detail |
|---|---|
| STT port | `8001` on `orin-nano` |
| TTS port | `8880` on `orin-nano` |
| STT systemd | Managed externally (Faster-Whisper server) |
| TTS systemd | `raphael-tts` on `orin-nano` |
| Training timer | `raphael-tts-nightly-train.timer` (03:00 daily) |
| Health check | `GET /health` on port `8880` |
| Config source | `config.py` → `.env` overrides |

Key playbooks in `homelab-iac/playbooks/`:

- `deploy-orin-kokoro.yml` — deploys Kokoro sidecar to Orin Nano
- `migrate-tier0-to-orin-nano.yml` — includes Kokoro FastAPI app template
- `migrate-raphael-voice.yml` — fine-tuned voice export & deploy
- `nightly-tts-train.yml` — GPT-SoVITS autonomous training
- `deploy_raphael_tts_ubuntu.yml` — legacy Piper on Ubuntu
- `deploy_raphael_tts_alpine.yml` — legacy Piper on Alpine

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio. |
| **ONNX** | Open Neural Network Exchange — an open format for representing trained ML models that can run across different frameworks and hardware. |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio (filtering, normalization, gain) to improve quality. |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's platform for GPU-accelerated general

---
*Curated by Raphael from Git + RAG on 2026-12-16 11:29 AM EST.*
