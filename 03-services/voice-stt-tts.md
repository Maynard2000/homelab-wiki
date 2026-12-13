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
| `kokoro-v1.0.onnx` | Quantized Kokoro-82M model |
| `voices-v1.0.bin` | Voice embeddings binary |
| `raphael_dsp.json` | Custom DSP post-processing config |

The FastAPI app uses two lazy-loaded globals (`_kokoro`, `_dsp`). On first request, `get_engine()` instantiates `Kokoro(MODEL_PATH, VOICES_PATH)` and `get_dsp()` reads the JSON config. The `apply_raphael_dsp()` function takes raw numpy audio arrays and the sample rate, applies the DSP chain, and returns encoded audio bytes. The service listens on port **8880** and exposes `/v1/audio/speech` (referenced by `TTS_URL` in `config.py`).

### Faster-Whisper STT

Faster-Whisper runs on `orin-nano` at port **8001**, exposing an OpenAI-compatible `/v1/audio/transcriptions` endpoint. The URL is configured via the `STT_URL` environment variable in `config.py`, defaulting to `http://192.168.1.116:8001/v1/audio/transcriptions`.

### Legacy Piper TTS

Two Ansible playbooks deployed Piper TTS historically:

- **`deploy_raphael_tts_ubuntu.yml`** — targets `thinkpad-p53`, installs `onnxruntime-gpu` in a venv at `/opt/piper/venv`, downloads the `en_US-amy-medium` voice model, and deploys a `server.py` that uses `CUDAExecutionProvider` for GPU-accelerated inference. Phonemization is handled by `espeak-ng`.
- **`deploy_raphael_tts_alpine.yml`** — targets `worker-01` (Alpine Linux), installs native `py3-onnxruntime` and `espeak-ng` via `apk` (zero C++ compilation), deploys a synthesis wrapper script.

Both playbooks also deploy a reference audio extraction script (`extract_ref.sh`) that uses `yt-dlp` and `ffmpeg` to pull and normalize a reference clip from YouTube for voice cloning.

### Voice Migration Pipeline

The `migrate-raphael-voice.yml` playbook orchestrates the full voice lifecycle:

1. **Export** — finds the latest PyTorch Lightning `.ckpt` on `thinkpad-p53`, exports it to `raphael.onnx` via `piper.train.export_onnx`.
2. **Deploy** — copies `raphael.onnx` + `raphael.onnx.json` to `agx-orin` at `/opt/raphael-multimodal/tts/voices/`, restarts `raphael-tts`, and verifies health at `http://localhost:8880/health`.
3. **Retire** — stops and disables legacy `raphael-tts` on `thinkpad-p53` and `worker-01`.

### GPT-SoVITS Nightly Training

The `nightly-tts-train.yml` playbook configures autonomous voice optimization on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`.
- Creates a systemd oneshot service (`raphael-tts-nightly-train.service`) running under user `maynard` with CUDA library paths pointing to the GPT-SoVITS venv at `/opt/gpt-sovits/venv`.
- A companion timer fires daily at **03:00 AM**.
- Grants `maynard` passwordless `systemctl` access for `gpt-sovits-backend` and `raphael-tts` start/stop/restart only (via `/etc/sudoers.d/raphael-tts-train`).

## Deployment & Wiring

### Ports & Endpoints

| Service | Port | Endpoint | Host |
|---|---|---|---|
| Faster-Whisper STT | `8001` | `/v1/audio/transcriptions` | `orin-nano` |
| Kokoro TTS | `8880` | `/v1/audio/speech` | `orin-nano` |
| Piper TTS (legacy) | `8880` | `/health` | `agx-orin` |

### Systemd Services

| Unit | Type | Host | Trigger |
|---|---|---|---|
| `raphael-tts` | long-running | `orin-nano`, `agx-orin` | Manual/boot |
| `raphael-tts-nightly-train` | oneshot | `orin-nano` | Timer (03:00) |
| `gpt-sovits-backend` | long-running | `orin-nano` | Manual/boot |

### Ansible Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper TTS + GPU |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Legacy Piper TTS (Alpine) |
| `migrate-raphael-voice.yml` | `thinkpad-p53`, `agx-orin`, `worker-01` | Export & deploy fine-tuned voice |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS nightly training |
| `

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 03:52 AM EST.*
