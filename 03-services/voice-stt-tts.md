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
| `kokoro-v1.0.onnx` | Quantized Kokoro-82M model weights |
| `voices-v1.0.bin` | Pre-built voice embeddings |
| `raphael_dsp.json` | Custom DSP post-processing config |

The FastAPI app uses two lazy-loaded globals (`_kokoro`, `_dsp`). On first request, `get_engine()` instantiates `Kokoro(MODEL_PATH, VOICES_PATH)` and `get_dsp()` reads the JSON config. The `apply_raphael_dsp()` function takes raw numpy audio and sample rate, applies the DSP chain, and returns encoded audio bytes. The endpoint is exposed at `TTS_URL` (`http://orin-nano:8880/v1/audio/speech`).

### Faster-Whisper STT

Faster-Whisper runs on port `8001` on the Orin Nano, exposing an OpenAI-compatible `/v1/audio/transcriptions` endpoint. The URL is configured via the `STT_URL` environment variable in `config.py`, defaulting to `http://192.168.1.116:8001/v1/audio/transcriptions`.

### Legacy Piper TTS

Two Ansible playbooks deployed Piper on earlier hardware:

- **`deploy_raphael_tts_ubuntu.yml`** — targets `thinkpad-p53`. Installs `onnxruntime-gpu` in a venv at `/opt/piper/venv`, downloads `en_US-amy-medium.onnx` + `.json` to `/opt/piper/voices/`, and deploys a `server.py` that uses `CUDAExecutionProvider` with CPU fallback. Phonemization is handled by `espeak-ng --ipa=3`.
- **`deploy_raphael_tts_alpine.yml`** — targets `worker-01` (Alpine). Uses native `apk` packages (`py3-onnxruntime`, `py3-numpy`, `espeak-ng`) for zero C++ compilation. Also deploys a reference audio extractor script that pulls a clip from YouTube via `yt-dlp` and normalizes it with `ffmpeg` (highpass 120 Hz, lowpass 8 kHz, loudnorm to −16 LUFS).

### Voice Migration Playbook

`migrate-raphael-voice.yml` is a three-play pipeline:

1. **Export on `thinkpad-p53`** — finds the newest `.ckpt` Lightning checkpoint, exports it to `raphael.onnx` via `piper.train.export_onnx`, copies `config.json` alongside it, and fetches both files to `ai-master` staging at `/tmp/raphael-voice/`.
2. **Deploy on `agx-orin`** — copies `raphael.onnx` and `raphael.onnx.json` to `/opt/raphael-multimodal/tts/voices/`, restarts `raphael-tts`, and verifies health at `http://localhost:8880/health` (5 retries, 1 s delay).
3. **Retire on `worker-01`** — stops and disables the legacy `raphael-tts` service.

### Nightly GPT-SoVITS Training

`nightly-tts-train.yml` configures autonomous voice optimization on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`.
- Creates a sudoers rule (`/etc/sudoers.d/raphael-tts-train`) allowing `maynard` to start/stop/restart `gpt-sovits-backend` and `raphael-tts` without a password.
- Installs a **systemd oneshot service** (`raphael-tts-nightly-train.service`) with `LD_LIBRARY_PATH` pointing to CUDA 12.6 libs for aarch64, plus a companion **timer** that fires daily at **03:00 AM**.

## Deployment & Wiring

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8001` | Faster-Whisper STT | HTTP (OpenAI-compat) |
| `8880` | Kokoro TTS / Piper TTS | HTTP |

Both ports are bound on `orin-nano` (`192.168.1.116`). The `config.py` file wires them via `STT_URL` and `TTS_URL` environment variables, so any service in the lab can reach voice capabilities by importing `config` and referencing those URLs.

### Systemd Units

| Unit | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `orin-nano` | long-running | Manual / boot |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | Timer (03:00) |
| `raphael-tts-nightly-train.timer` | `orin-nano` | timer | Daily |

The nightly training service runs as user `maynard` from `/opt/raphael-tts-dataset/train_sage/` using the GPT-SoVITS venv at `/opt/gpt-sovits/venv`. It requires CUDA 12.6 libraries on aarch64 and manages its own service lifecycle via the passwordless sudoers rule.

### Playbook Summary

| Playbook | Target | Purpose |
|---|---|---|

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 11:18 PM EST.*
