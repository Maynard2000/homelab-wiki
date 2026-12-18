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
- **`apply_raphael_dsp(audio, sr)`** — applies the DSP configuration (EQ, normalization, etc.) to raw audio arrays before encoding to bytes.

Model paths are templated via Ansible variables (`{{ kokoro_dir }}`) and resolve to `/opt/raphael-multimodal/tts/`. The service listens on port **8880** and exposes a `/health` endpoint for readiness checks.

### STT — Faster-Whisper

Configured via `config.py`:

```
STT_URL = os.getenv("STT_URL",
    f"http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions")
```

This follows the OpenAI Whisper API contract, accepting audio files and returning transcription JSON. The Orin Nano's CUDA support accelerates inference on the ARM GPU.

### TTS URL Routing

The primary TTS endpoint is wired in `config.py`:

```
TTS_URL = os.getenv("TTS_URL",
    f"http://{ORIN_NANO_HOST}:8880/v1/audio/speech")
```

All consumers (Raphael's response pipeline, voice assistants) call this single URL. The Kokoro sidecar handles voice selection and synthesis internally.

### Legacy Piper Deployment

Two Ansible playbooks handle the legacy Piper stack:

- **`deploy_raphael_tts_ubuntu.yml`** — targets Ubuntu nodes (e.g., `thinkpad-p53`). Installs `onnxruntime-gpu`, `espeak-ng`, `ffmpeg`, downloads the `en_US-amy-medium` ONNX model, and deploys a `ThreadingHTTPServer`-based TTS server at `/opt/piper/server.py` using CUDA execution provider.
- **`deploy_raphael_tts_alpine.yml`** — targets Alpine-based worker nodes. Uses `apk` for native packages (`py3-onnxruntime`, `py3-numpy`, `espeak-ng`), deploys to `/opt/raphael-tts`, and includes a reference audio extraction script (`extract_ref.sh`) that pulls and processes a YouTube clip via `yt-dlp` + `ffmpeg`.

### Voice Migration Playbook

`migrate-raphael-voice.yml` orchestrates the full voice lifecycle:

1. **Export** — finds the latest PyTorch Lightning `.ckpt` on `thinkpad-p53`, exports to `raphael.onnx` via `piper.train.export_onnx`.
2. **Deploy** — copies `raphael.onnx` + `raphael.onnx.json` to `agx-orin` at `/opt/raphael-multimodal/tts/voices/`, restarts `raphael-tts` systemd service, and verifies health at `http://localhost:8880/health`.
3. **Retire** — stops and disables legacy `raphael-tts` on `thinkpad-p53` and `worker-01`.

### Nightly GPT-SoVITS Training

`nightly-tts-train.yml` configures autonomous voice optimization on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`.
- Creates a `Type=oneshot` systemd service (`raphael-tts-nightly-train.service`) running under user `maynard` with CUDA library paths set via `LD_LIBRARY_PATH`.
- Grants passwordless `sudo` for `gpt-sovits-backend` and `raphael-tts` service control via `/etc/sudoers.d/raphael-tts-train`.
- Activates a **03:00 AM daily timer** (`raphael-tts-nightly-train.timer`) to trigger training runs.

## Deployment & Wiring

| Component | Port | Protocol | Systemd Unit |
|---|---|---|---|
| Faster-Whisper STT | `8001` | HTTP REST | — |
| Kokoro TTS | `8880` | HTTP REST | `raphael-tts` |
| GPT-SoVITS training | — | oneshot | `raphael-tts-nightly-train` |

**Key systemd units on `orin-nano`:**

- **`raphael-tts`** — the Kokoro TTS server (long-running). Restarted after voice model updates.
- **`raphael-tts-nightly-train`** — oneshot service triggered by timer at 03:00 daily. Runs `autonomous_voice_optimizer.py` from the GPT-SoVITS venv at `/opt/gpt-sovits/venv`.

**Playbook summary:**

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper TTS server |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Alpine-native Piper TTS |
| `migrate-raphael-voice.yml` | multi-host | Export, deploy, retire voice |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS nightly training |

**Environment variables** (from `config.py`):

- `STT_URL` — defaults to `http://orin-nano.home:8001/v1/audio/trans

---
*Curated by Raphael from Git + RAG on 2026-12-18 07:09 AM EST.*
