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

| File | Role |
|---|---|
| `kokoro-v1.0.onnx` | Quantized Kokoro-82M model |
| `voices-v1.0.bin` | Pre-built voice embeddings |
| `raphael_dsp.json` | Custom DSP post-processing config |

The FastAPI app uses two lazy-loaded globals (`_kokoro`, `_dsp`) initialized on first request. The `apply_raphael_dsp()` function reads the DSP config and applies signal-processing transforms to the raw audio array before encoding it to bytes. The service listens on port **8880** and exposes `/v1/audio/speech` (referenced as `TTS_URL` in `config.py`).

### Faster-Whisper STT

Faster-Whisper runs on `orin-nano:8001` and exposes an OpenAI-compatible `/v1/audio/transcriptions` endpoint. The URL is configured via the `STT_URL` environment variable in `config.py`, defaulting to `http://192.168.1.116:8001/v1/audio/transcriptions`.

### Legacy Piper TTS

Two Ansible playbooks deployed Piper-based TTS:

- **`deploy_raphael_tts_ubuntu.yml`** — targets `thinkpad-p53`. Installs `onnxruntime-gpu` in a venv at `/opt/piper/venv`, downloads the `en_US-amy-medium` voice model, and deploys a raw `http.server`-based Python TTS server (`/opt/piper/server.py`) that uses `espeak-ng` for phoneme ID mapping and CUDA-accelerated ONNX inference.
- **`deploy_raphael_tts_alpine.yml`** — targets `worker-01` (Alpine). Uses native `apk` packages (`py3-onnxruntime`, `py3-numpy`, `espeak-ng`) for zero-compilation deployment. Also deploys a reference audio extractor script (`extract_ref.sh`) that pulls a clip from YouTube via `yt-dlp` and normalizes it with `ffmpeg` (highpass/lowpass/loudnorm).

### Voice Migration Playbook

**`migrate-raphael-voice.yml`** orchestrates a three-host migration:

1. **thinkpad-p53** — finds the latest PyTorch Lightning `.ckpt` checkpoint, exports it to `raphael.onnx` via `piper.train.export_onnx`, then fetches the artifacts to the control node.
2. **agx-orin** — copies `raphael.onnx` + `raphael.onnx.json` into `/opt/raphael-multimodal/tts/voices/`, restarts `raphael-tts`, and verifies health at `http://localhost:8880/health`.
3. **worker-01** — stops and disables the legacy `raphael-tts` systemd service.

### GPT-SoVITS Nightly Training

**`nightly-tts-train.yml`** deploys an autonomous voice optimizer on `orin-nano`:

- Script: `/opt/raphael-tts-dataset/train_sage/autonomous_voice_optimizer.py`
- Virtualenv: `/opt/gpt-sovits/venv`
- Systemd service: `raphael-tts-nightly-train.service` (type `oneshot`)
- Timer: `raphael-tts-nightly-train.timer` fires daily at **03:00 AM**
- The service sets `LD_LIBRARY_PATH` to include CUDA 12.6 libraries for aarch64
- A sudoers rule (`/etc/sudoers.d/raphael-tts-train`) grants `maynard` passwordless `systemctl` control over `gpt-sovits-backend` and `raphael-tts` only

## Deployment & Wiring

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8001` | Faster-Whisper STT | HTTP (OpenAI-compat) |
| `8880` | Kokoro TTS / legacy Piper | HTTP |

### Systemd Services

| Unit | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `orin-nano` | long-running | manual/boot |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | 03:00 timer |
| `gpt-sovits-backend` | `orin-nano` | long-running | manual/boot |

### Environment Variables (from `config.py`)

| Variable | Default |
|---|---|
| `STT_URL` | `http://192.168.1.116:8001/v1/audio/transcriptions` |
| `TTS_URL` | `http://192.168.1.116:8880/v1/audio/speech` |

### Key Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-kokoro.yml` | `orin-nano` | Deploy Kokoro-82M sidecar |
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` | Migrate Kokoro from staging |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper TTS (Ubuntu) |
| `deploy_raphael_tts_alpine.yml` | `

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 07:57 PM EST.*
