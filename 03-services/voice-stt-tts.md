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

| File | Role |
|---|---|
| `kokoro-v1.0.onnx` | Quantized Kokoro-82M model |
| `voices-v1.0.bin` | Voice embeddings binary |
| `raphael_dsp.json` | Custom DSP post-processing config |

The FastAPI app uses two lazy-loaded globals — `_kokoro` (the `Kokoro` engine instance) and `_dsp` (the DSP config dict). On each synthesis request, `apply_raphael_dsp()` reads the DSP config and post-processes the raw audio array before encoding it to bytes. The endpoint is exposed at `TTS_URL` (`http://orin-nano:8880/v1/audio/speech`), following the OpenAI-compatible speech API shape.

### Faster-Whisper STT

Faster-Whisper runs on port `8001` on the Orin Nano, configured via `STT_URL` in `config.py`. It exposes `/v1/audio/transcriptions`, accepting audio uploads and returning text — the same interface shape as OpenAI's Whisper API, making it a drop-in replacement for any client code.

### Legacy Piper TTS

Two Ansible playbooks handle the original Piper deployment:

- **`deploy_raphael_tts_ubuntu.yml`** — targets Ubuntu nodes (e.g., ThinkPad P53). Installs `onnxruntime-gpu` in a venv at `/opt/piper/venv`, downloads the `en_US-amy-medium` voice model, and deploys a `server.py` that runs an ONNX inference session with `CUDAExecutionProvider` fallback to CPU. Phonemization is handled by `espeak-ng`.
- **`deploy_raphael_tts_alpine.yml`** — targets Alpine-based worker nodes. Uses `apk` packages (`py3-onnxruntime`, `py3-numpy`, `espeak-ng`) for zero-compilation deployment. Also includes a reference audio extractor script (`extract_ref.sh`) that pulls a clip from YouTube via `yt-dlp` and normalizes it with `ffmpeg` (highpass/lowpass filtering, loudness normalization to −16 LUFS).

### Voice Migration Playbook

`migrate-raphael-voice.yml` orchestrates the full voice lifecycle across three hosts:

1. **ThinkPad P53** — finds the latest PyTorch Lightning `.ckpt` checkpoint, exports it to `raphael.onnx` via `piper.train.export_onnx`, then fetches the artifacts to the control node.
2. **AGX Orin** — copies `raphael.onnx` + `raphael.onnx.json` into `/opt/raphael-multimodal/tts/voices/`, restarts `raphael-tts`, and verifies health at `http://localhost:8880/health`.
3. **Worker-01** — stops and disables the legacy `raphael-tts` service (cleanup).

### GPT-SoVITS Nightly Training

`nightly-tts-train.yml` deploys an autonomous voice optimizer on the Orin Nano:

- **Script**: `autonomous_voice_optimizer.py` at `/opt/raphael-tts-dataset/train_sage/`
- **Venv**: `/opt/gpt-sovits/venv` (Python 3.10 with CUDA 12.6 libraries)
- **Systemd**: `raphael-tts-nightly-train.service` (oneshot) + `.timer` (daily at 03:00)
- **Sudoers**: `/etc/sudoers.d/raphael-tts-train` grants `maynard` passwordless `systemctl` control over `gpt-sovits-backend` and `raphael-tts` only

The `LD_LIBRARY_PATH` is explicitly set to include NVIDIA CUDA shared libraries (`cudss`, `cusparselt`, `cuda-12.6`) for aarch64.

## Deployment & Wiring

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8001` | Faster-Whisper STT | HTTP (OpenAI-compat) |
| `8880` | Kokoro TTS / Piper TTS | HTTP (OpenAI-compat) |

### Systemd Services

| Unit | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `orin-nano`, `agx-orin` | long-running | manual/boot |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | timer (03:00) |
| `gpt-sovits-backend` | `orin-nano` | long-running | manual/boot |

### Config.py Environment Variables

| Variable | Default | Purpose |
|---|---|---|
| `STT_URL` | `http://192.168.1.116:8001/...` | Whisper endpoint |
| `TTS_URL` | `http://192.168.1.116:8880/...` | Kokoro endpoint |

Both default to the Orin Nano host (`ORIN_NANO_HOST`). Override via `.env` if the service moves.

### Key Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-kokoro.yml` | `orin-nano` | Deploy Kokoro sidecar |
| `migrate-tier0-to-orin

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 02:35 AM EST.*
