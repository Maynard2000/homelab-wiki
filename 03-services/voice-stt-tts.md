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
| `voices-v1.0.bin` | Pre-trained voice embeddings |
| `raphael_dsp.json` | Custom DSP post-processing config |

The FastAPI app uses two lazy-loaded globals (`_kokoro`, `_dsp`). On first request, `get_engine()` instantiates `Kokoro(MODEL_PATH, VOICES_PATH)` and `get_dsp()` reads the JSON config. The `apply_raphael_dsp()` function takes raw numpy audio and sample rate, applies the DSP chain, and returns encoded bytes. The service listens on port **8880** and exposes `/v1/audio/speech` (OpenAI-compatible) and `/health`.

### Faster-Whisper STT

Referenced via `STT_URL` in `config.py`, defaulting to `http://192.168.1.116:8001/v1/audio/transcriptions`. This is a standard OpenAI-compatible transcription endpoint—Raphael sends audio, receives text.

### Legacy Piper TTS

Two Ansible playbooks deploy Piper on different OS families:

- **`deploy_raphael_tts_ubuntu.yml`** — targets `thinkpad-p53`. Installs `onnxruntime-gpu` in a venv at `/opt/piper/venv`, downloads `en_US-amy-medium.onnx` + `.json` to `/opt/piper/voices/`, and deploys a `server.py` that uses `CUDAExecutionProvider` for GPU-accelerated inference. Phonemization goes through `espeak-ng --ipa=3`.

- **`deploy_raphael_tts_alpine.yml`** — targets `worker-01` (Alpine). Uses native `apk` packages (`py3-onnxruntime`, `py3-numpy`, `espeak-ng`) for zero-compilation deployment to `/opt/raphael-tts/`. Also includes a reference-audio extraction script (`extract_ref.sh`) that pulls a clip from YouTube via `yt-dlp` and normalizes it with `ffmpeg` (highpass/lowpass/loudnorm to 22050 Hz mono).

### Voice Migration Pipeline

The `migrate-raphael-voice.yml` playbook handles the full lifecycle:

1. **Export** — finds the newest `.ckpt` Lightning checkpoint on `thinkpad-p53`, exports it to `raphael.onnx` via `piper.train.export_onnx`, and fetches the artifacts to `ai-master` staging at `/tmp/raphael-voice/`.
2. **Deploy** — copies `raphael.onnx` + `raphael.onnx.json` to `agx-orin` at `/opt/raphael-multimodal/tts/voices/`, restarts `raphael-tts`, and verifies health at `http://localhost:8880/health`.
3. **Retire** — stops and disables the legacy `raphael-tts` systemd service on both `thinkpad-p53` and `worker-01`.

### GPT-SoVITS Nightly Training

The `nightly-tts-train.yml` playbook configures autonomous voice optimization on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`.
- Creates a sudoers rule (`/etc/sudoers.d/raphael-tts-train`) allowing `maynard` to start/stop/restart `gpt-sovits-backend` and `raphael-tts` without a password.
- Installs a **systemd oneshot service** (`raphael-tts-nightly-train.service`) with `LD_LIBRARY_PATH` pointing into the GPT-SoVITS venv's CUDA libraries (cudss, cusparselt, CUDA 12.6).
- Activates a **daily timer** at **03:00 AM** (`raphael-tts-nightly-train.timer`).

## Deployment & Wiring

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8001` | Faster-Whisper STT | HTTP (OpenAI-compat) |
| `8880` | Kokoro TTS / Piper TTS | HTTP (OpenAI-compat) |

### Systemd Services

| Unit | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `orin-nano`, `agx-orin` | long-running | Manual / boot |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | Timer (03:00) |
| `gpt-sovits-backend` | `orin-nano` | long-running | Manual / boot |

### Ansible Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper TTS + venv |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Native Alpine Piper TTS |
| `migrate-raphael-voice.yml` | P53 → AGX Orin | Export & deploy fine-tuned voice |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS nightly optimizer |
| `deploy-orin-kokoro.yml

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 08:38 PM EST.*
