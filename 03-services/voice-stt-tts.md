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

The Kokoro server lives at `/opt/raphael-multimodal/tts/` on the Orin Nano. Key files:

| File | Purpose |
|---|---|
| `kokoro-v1.0.onnx` | Quantized Kokoro-82M model |
| `voices-v1.0.bin` | Voice embedding binary |
| `raphael_dsp.json` | Custom DSP post-processing config |

The FastAPI app uses lazy-loading globals (`_kokoro`, `_dsp`) — the model and DSP config are only loaded on the first request, keeping cold-start fast. The `apply_raphael_dsp()` function post-processes raw audio arrays before returning bytes.

### Faster-Whisper STT

Referenced via `STT_URL` in `config.py`, defaulting to `http://192.168.1.116:8001/v1/audio/transcriptions`. This is an OpenAI-compatible endpoint, meaning any client that speaks the OpenAI audio API can transcribe through it.

### Legacy Piper TTS

Two Ansible playbooks deploy Piper on different OS families:

- **`deploy_raphael_tts_ubuntu.yml`** — targets Ubuntu nodes (e.g., `thinkpad-p53`). Installs `onnxruntime-gpu` in a venv at `/opt/piper/venv`, downloads `en_US-amy-medium.onnx` + `.json` to `/opt/piper/voices/`, and deploys a `server.py` that uses `CUDAExecutionProvider` for GPU-accelerated inference. Phonemization is handled by `espeak-ng`.

- **`deploy_raphael_tts_alpine.yml`** — targets Alpine-based worker nodes (e.g., `worker-01`). Uses `apk` packages (`py3-onnxruntime`, `py3-numpy`, `espeak-ng`) for zero-compilation native ONNX inference. Also deploys a reference audio extractor script that pulls a clip from YouTube via `yt-dlp` and normalizes it with `ffmpeg` (highpass/lowpass/loudnorm).

### Voice Migration Pipeline

The `migrate-raphael-voice.yml` playbook orchestrates a three-host workflow:

1. **thinkpad-p53**: Finds the latest PyTorch Lightning `.ckpt` checkpoint, exports it to `raphael.onnx` via `piper.train.export_onnx`, then fetches the ONNX files to `ai-master` staging.
2. **agx-orin**: Copies `raphael.onnx` + `.json` to `/opt/raphael-multimodal/tts/voices/`, restarts `raphael-tts`, and verifies health at `http://localhost:8880/health`.
3. **worker-01**: Stops and disables the legacy `raphael-tts` service (cleanup).

### GPT-SoVITS Nightly Training

The `nightly-tts-train.yml` playbook configures autonomous voice optimization on the Orin Nano:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`.
- Creates a sudoers rule (`/etc/sudoers.d/raphael-tts-train`) allowing `maynard` to start/stop/restart `gpt-sovits-backend` and `raphael-tts` without a password.
- Installs a **systemd oneshot service** (`raphael-tts-nightly-train.service`) with `LD_LIBRARY_PATH` pointing to CUDA 12.6 and GPT-SoVITS venv libraries.
- Activates a **daily timer** at 03:00 AM via `raphael-tts-nightly-train.timer`.

## Deployment & Wiring

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8001` | Faster-Whisper STT | HTTP (OpenAI-compat) |
| `8880` | Kokoro / Piper TTS | HTTP |

### Systemd Units

| Unit | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `orin-nano`, `agx-orin` | long-running | Manual/boot |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | Timer (03:00) |
| `gpt-sovits-backend` | `orin-nano` | long-running | Manual/boot |

### Key Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-kokoro.yml` | `orin-nano` | Deploy Kokoro-82M sidecar |
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` | Migrate services to Orin Nano |
| `deploy_raphael_tts_ubuntu.yml` | Ubuntu workers | Legacy Piper TTS |
| `deploy_raphael_tts_alpine.yml` | Alpine workers | Legacy Piper TTS |
| `migrate-raphael-voice.yml` | Multi-host | Export & deploy fine-tuned voice |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS nightly training |

### Environment Variables (config.py)

- `STT_URL` — defaults to `http://192.168.1.116:8001/v1/audio/transcriptions`
- `TTS_URL` — defaults to `http://192.168.1.116:8880/v1/audio/speech`

Both are over

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 03:13 AM EST.*
