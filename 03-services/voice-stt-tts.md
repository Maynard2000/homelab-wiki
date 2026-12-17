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
- **`apply_raphael_dsp(audio, sr)`** — applies the DSP configuration to raw NumPy audio arrays before encoding to bytes.

Model paths are templated via Ansible (`{{ kokoro_dir }}`), resolving to `/opt/raphael-multimodal/tts` at deploy time. The service listens on port **8880** and exposes a `/health` endpoint for readiness checks.

### STT — Faster-Whisper

Configured via `config.py`:

```
STT_URL = os.getenv("STT_URL",
    f"http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions")
```

The endpoint follows the OpenAI Whisper API contract, accepting audio uploads and returning transcription JSON. Raphael's core loop calls this URL whenever voice input is received.

### TTS URL Wiring

```
TTS_URL = os.getenv("TTS_URL",
    f"http://{ORIN_NANO_HOST}:8880/v1/audio/speech")
```

Both `STT_URL` and `TTS_URL` default to `orin-nano.home` and can be overridden via `.env`.

### Legacy Piper TTS (Historical)

Two Ansible playbooks deployed Piper on earlier hardware:

- **`deploy_raphael_tts_ubuntu.yml`** — targets `thinkpad-p53`; installs `onnxruntime-gpu` in a venv at `/opt/piper`, downloads `en_US-amy-medium.onnx`, and deploys a `ThreadingHTTPServer`-based `server.py` that runs ONNX inference with `CUDAExecutionProvider`.
- **`deploy_raphael_tts_alpine.yml`** — targets `worker-01`; uses `apk` packages (`py3-onnxruntime`, `espeak-ng`) for a zero-compilation Alpine deployment at `/opt/raphael-tts`.

Both playbooks also deploy a reference-audio extractor script (`extract_ref.sh`) that pulls a YouTube clip via `yt-dlp`, applies `ffmpeg` filtering (highpass 120 Hz, lowpass 8 kHz, loudness normalization), and saves a clean 22 kHz WAV reference for voice cloning.

### Voice Migration Playbook

`migrate-raphael-voice.yml` orchestrates the full voice lifecycle across three hosts:

1. **thinkpad-p53** — finds the latest PyTorch Lightning `.ckpt`, exports it to `raphael.onnx` via `piper.train.export_onnx`, fetches artifacts to `ai-master` staging, then stops/disables the legacy `raphael-tts` service.
2. **agx-orin** — copies `raphael.onnx` + `raphael.onnx.json` to `/opt/raphael-multimodal/tts/voices`, restarts `raphael-tts`, and verifies health at `http://localhost:8880/health` (5 retries, 1 s delay).
3. **worker-01** — stops and disables any remaining legacy `raphael-tts` service.

### Nightly GPT-SoVITS Training

`nightly-tts-train.yml` configures autonomous voice optimization on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`.
- Creates a sudoers rule (`/etc/sudoers.d/raphael-tts-train`) granting `maynard` passwordless `systemctl` control over `gpt-sovits-backend` and `raphael-tts` only.
- Installs a **systemd oneshot service** (`raphael-tts-nightly-train.service`) with `LD_LIBRARY_PATH` pointing to CUDA 12.6 and GPT-SoVITS venv libraries.
- Activates a **daily timer** at 03:00 AM via `raphael-tts-nightly-train.timer`.

## Deployment & Wiring

| Component | Port | Protocol | Host |
|---|---|---|---|
| Faster-Whisper STT | `8001` | HTTP (OpenAI-compat) | `orin-nano` |
| Kokoro TTS | `8880` | HTTP (FastAPI) | `orin-nano` |
| GPT-SoVITS backend | — | systemd-managed | `orin-nano` |

**Key systemd units on `orin-nano`:**

- `raphael-tts` — the Kokoro TTS server (port 8880).
- `gpt-sovits-backend` — the GPT-SoVITS inference backend.
- `raphael-tts-nightly-train.service` — oneshot training job.
- `raphael-tts-nightly-train.timer` — triggers training daily at 03:00.

**Playbook summary:**

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper TTS + venv |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Legacy Piper TTS (Alpine) |
| `migrate-raphael-voice.yml` | p53 → agx-orin | Export & deploy fine-tuned voice |
|

---
*Curated by Raphael from Git + RAG on 2026-12-17 07:27 AM EST.*
