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
| `voices-v1.0.bin` | Pre-built voice embeddings |
| `raphael_dsp.json` | Custom DSP post-processing config |

The FastAPI app uses two lazy-loaded globals (`_kokoro`, `_dsp`). On first request, `get_engine()` instantiates `Kokoro(MODEL_PATH, VOICES_PATH)` and `get_dsp()` reads the JSON config. The `apply_raphael_dsp()` function takes raw numpy audio and sample rate, applies the DSP chain, and returns encoded bytes. The service listens on port **8880** and exposes `/v1/audio/speech` (matching the `TTS_URL` in `config.py`) and a `/health` endpoint.

### Faster-Whisper STT

Faster-Whisper runs on `orin-nano:8001` and exposes an OpenAI-compatible `/v1/audio/transcriptions` endpoint. The `STT_URL` environment variable in `config.py` defaults to `http://192.168.1.116:8001/v1/audio/transcriptions`.

### Legacy Piper TTS

Two Ansible playbooks deployed Piper to different targets:

- **`deploy_raphael_tts_ubuntu.yml`** — targets `thinkpad-p53`. Installs `onnxruntime-gpu` in a venv at `/opt/piper/venv`, downloads `en_US-amy-medium.onnx` + `.json` to `/opt/piper/voices/`, and deploys a `server.py` that uses `CUDAExecutionProvider` with CPU fallback. Phonemization goes through `espeak-ng --ipa=3`.
- **`deploy_raphael_tts_alpine.yml`** — targets `worker-01` (Alpine). Uses native `apk` packages (`py3-onnxruntime`, `py3-numpy`, `espeak-ng`) for zero C++ compilation. Deploys to `/opt/raphael-tts/` with a synthesis wrapper script.

Both playbooks also deploy an `extract_ref.sh` script that pulls a reference audio clip from YouTube via `yt-dlp`, applies highpass/lowpass filtering and loudness normalization with `ffmpeg`, and saves a clean 22050 Hz mono WAV for voice cloning reference.

### Fine-Tuned Voice Export & Migration

The `migrate-raphael-voice.yml` playbook handles the full voice lifecycle:

1. **Export** — finds the newest `.ckpt` Lightning checkpoint on `thinkpad-p53`, exports it to `raphael.onnx` via `piper.train.export_onnx`, copies the config JSON alongside it.
2. **Deploy** — fetches the ONNX files to `ai-master` staging, copies them to `/opt/raphael-multimodal/tts/voices/` on `agx-orin`, restarts `raphael-tts`, and verifies health at `http://localhost:8880/health`.
3. **Retire** — stops and disables legacy `raphael-tts` on `thinkpad-p53` and `worker-01`.

### GPT-SoVITS Nightly Training

The `nightly-tts-train.yml` playbook configures autonomous voice optimization on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`.
- Creates a systemd oneshot service (`raphael-tts-nightly-train.service`) running under user `maynard` with `LD_LIBRARY_PATH` pointing to CUDA 12.6 and GPT-SoVITS venv libraries.
- A companion timer fires daily at **03:00 AM**.
- Grants `maynard` passwordless `systemctl` access to `gpt-sovits-backend` and `raphael-tts` services only (scoped via `/etc/sudoers.d/raphael-tts-train`).

## Deployment & Wiring

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8001` | Faster-Whisper STT | HTTP (OpenAI-compat) |
| `8880` | Kokoro TTS / Piper TTS | HTTP |

### Systemd Services

| Unit | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `orin-nano` | long-running | manual/boot |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | timer 03:00 |
| `gpt-sovits-backend` | `orin-nano` | long-running | manual/boot |

### Ansible Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper TTS |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Legacy Piper (Alpine) |
| `migrate-raphael-voice.yml` | p53 → agx-orin | Voice export & deploy |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS training |
| `deploy-orin-kokoro.yml` | `orin-nano` | Kokoro-82M sidecar |

### Environment

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 07:09 AM EST.*
