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

- **Model path:** `kokoro-v1.0.onnx` — the quantized Kokoro-82M ONNX graph.
- **Voices path:** `voices-v1.0.bin` — pre-trained voice embeddings.
- **DSP config:** `raphael_dsp.json` — custom post-processing (EQ, normalization, etc.).

The `get_engine()` and `get_dsp()` functions use a global-singleton pattern: on first call they load the model/config into `_kokoro` and `_dsp` respectively; subsequent calls return the cached instance. The `apply_raphael_dsp()` function takes raw NumPy audio arrays and the sample rate, applies the DSP chain, and returns encoded audio bytes.

The endpoint is exposed at `TTS_URL` (`http://orin-nano:8880/v1/audio/speech`), following the OpenAI TTS API convention.

### Faster-Whisper STT

Faster-Whisper runs on `orin-nano` port `8001`, exposing `/v1/audio/transcriptions`. It accepts audio input and returns text transcripts via an OpenAI-compatible API. The URL is configured in `config.py` as:

```
STT_URL = f"http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions"
```

### Legacy Piper TTS (Historical)

The original Piper deployment used `en_US-amy-medium` as the base voice. Two Ansible playbooks handled deployment:

- **`deploy_raphael_tts_ubuntu.yml`** — targeted `thinkpad-p53`; installed `onnxruntime-gpu`, created a Python venv at `/opt/piper/venv`, downloaded the ONNX model, and deployed a `ThreadingHTTPServer`-based synthesis server using CUDA execution provider.
- **`deploy_raphael_tts_alpine.yml`** — targeted `worker-01`; used `apk` for native Alpine packages (`py3-onnxruntime`, `espeak-ng`, `ffmpeg`, `yt-dlp`) with zero C++ compilation.

Both playbooks also deployed a reference audio extraction script (`extract_ref.sh`) that pulled a clip from YouTube via `yt-dlp`, applied highpass/lowpass filtering and loudness normalization via `ffmpeg`, and saved a clean reference WAV for voice cloning.

### Voice Fine-Tuning & Migration

The **`migrate-raphael-voice.yml`** playbook orchestrated the full voice migration in three stages:

1. **Export on `thinkpad-p53`:** Found the latest PyTorch Lightning `.ckpt` checkpoint, exported it to `raphael.onnx` via `piper.train.export_onnx`, and fetched the artifacts to the Ansible control node.
2. **Deploy to `agx-orin`:** Copied `raphael.onnx` and `raphael.onnx.json` to `/opt/raphael-multimodal/tts/voices`, restarted the `raphael-tts` systemd service, and verified health at `http://localhost:8880/health`.
3. **Retire legacy:** Stopped and disabled `raphael-tts` on both `thinkpad-p53` and `worker-01`.

### Nightly GPT-SoVITS Training

The **`nightly-tts-train.yml`** playbook configures autonomous voice optimization on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`.
- Creates a sudoers rule (`/etc/sudoers.d/raphael-tts-train`) granting `maynard` passwordless `systemctl` control over `gpt-sovits-backend` and `raphael-tts` only.
- Installs a `oneshot` systemd service (`raphael-tts-nightly-train.service`) with CUDA library paths set via `LD_LIBRARY_PATH` for the GPT-SoVITS venv at `/opt/gpt-sovits/venv`.
- Activates a daily timer at **03:00 AM** (`raphael-tts-nightly-train.timer`).

## Deployment & Wiring

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8001` | Faster-Whisper STT | HTTP (OpenAI-compat) |
| `8880` | Kokoro TTS / legacy Piper | HTTP (OpenAI-compat) |

### Systemd Units

| Unit | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `orin-nano` | long-running | manual/boot |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | 03:00 timer |
| `gpt-sovits-backend` | `orin-nano` | long-running | manual/boot |

### Key Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-kokoro.yml` | `orin-nano` | Deploy Kokoro-82M sidecar |
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` | Migrate TTS to Orin Nano |
| `migrate-raphael-voice.yml` | `thinkpad-p53`, `agx-orin`, `worker-01` | Export & deploy fine-tuned voice |
| `nightly-tts-train.yml` | `orin-nano` | Nightly GPT-SoVITS training |
| `deploy_raphael_tts_ubuntu.yml`

---
*Curated by Raphael from Git + RAG on 2026-12-20 05:51 AM EST.*
