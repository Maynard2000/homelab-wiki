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

- **`_kokoro`** — instantiated on first call via `Kokoro(MODEL_PATH, VOICES_PATH)`, where `MODEL_PATH` points to `kokoro-v1.0.onnx` and `VOICES_PATH` to `voices-v1.0.bin`.
- **`_dsp`** — a JSON dict loaded from `raphael_dsp.json`, containing custom post-processing parameters (EQ, normalization, etc.).
- **`apply_raphael_dsp(audio, sr)`** — takes raw NumPy audio and sample rate, applies the DSP chain, and returns encoded audio bytes.

The endpoint is exposed at `TTS_URL` (`http://orin-nano:8880/v1/audio/speech`), following the OpenAI TTS API shape.

### Faster-Whisper STT

Faster-Whisper runs on `orin-nano` port `8001`, exposing `/v1/audio/transcriptions`. The URL is configured in `config.py` as:

```python
STT_URL = os.getenv("STT_URL", f"http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions")
```

This provides an OpenAI-compatible transcription endpoint that Raphael's runner and tools can call with audio input to get text output.

### Legacy Piper TTS (Historical)

Two Ansible playbooks deployed Piper-based TTS:

- **`deploy_raphael_tts_ubuntu.yml`** — targets `thinkpad-p53`, installs `onnxruntime-gpu` in a venv at `/opt/piper`, downloads `en_US-amy-medium.onnx`, and deploys a `ThreadingHTTPServer`-based Python server using CUDA execution provider.
- **`deploy_raphael_tts_alpine.yml`** — targets Alpine-based worker nodes, installs `py3-onnxruntime` and `espeak-ng` via `apk`, deploys a native synthesis wrapper at `/opt/raphael-tts/scripts/raphael_speak.py`.

Both use `espeak-ng` for phoneme ID mapping before ONNX inference.

### Voice Migration Playbook

`migrate-raphael-voice.yml` orchestrates the full voice lifecycle:

1. **Export** — finds the latest PyTorch Lightning `.ckpt` on `thinkpad-p53`, exports it to `raphael.onnx` via `piper.train.export_onnx`.
2. **Deploy** — copies `raphael.onnx` + `raphael.onnx.json` to `agx-orin` at `/opt/raphael-multimodal/tts/voices/`, restarts `raphael-tts`, and verifies health at `http://localhost:8880/health`.
3. **Retire** — stops and disables legacy `raphael-tts` on `thinkpad-p53` and `worker-01`.

### Nightly GPT-SoVITS Training

`nightly-tts-train.yml` configures autonomous voice optimization on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`.
- Creates a systemd oneshot service `raphael-tts-nightly-train.service` running under user `maynard` with CUDA library paths for GPT-SoVITS.
- Grants passwordless `sudo` for `gpt-sovits-backend` and `raphael-tts` service control via `/etc/sudoers.d/raphael-tts-train`.
- Activates a daily timer at **03:00 AM** via `raphael-tts-nightly-train.timer`.

## Deployment & Wiring

### Ports & Endpoints

| Endpoint | URL | Protocol |
|---|---|---|
| STT | `orin-nano:8001` | OpenAI-compatible |
| TTS | `orin-nano:8880` | OpenAI-compatible |

Both are configured in `config.py` using `ORIN_NANO_HOST` (defaults to `orin-nano.home`).

### Systemd Services

| Service | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `orin-nano` | long-running | manual/boot |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | 03:00 timer |
| `gpt-sovits-backend` | `orin-nano` | long-running | manual/boot |

The nightly training service sets `LD_LIBRARY_PATH` to include CUDA 12.6 paths for aarch64, ensuring GPT-SoVITS can access GPU libraries at runtime.

### Key Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-kokoro.yml` | `orin-nano` | Deploy Kokoro sidecar |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper TTS |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Legacy Alpine TTS |
| `migrate-raphael-voice.yml` | multi-host | Export & deploy voice |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS training |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** |

---
*Curated by Raphael from Git + RAG on 2026-12-15 08:33 PM EST.*
