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
- **`get_dsp()`** — reads `raphael_dsp.json` once, caching in `_dsp`.
- **`apply_raphael_dsp(audio, sr)`** — post-processes raw NumPy audio arrays through the DSP config before encoding to bytes.

Model artifacts are templated via Ansible variables (`{{ kokoro_dir }}`) and deployed by `deploy-orin-kokoro.yml`.

### STT Endpoint

Configured via `config.py`:

```
STT_URL = http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions
TTS_URL = http://{ORIN_NANO_HOST}:8880/v1/audio/speech
```

Both resolve through `orin-nano.home` by default. The STT service exposes an OpenAI-compatible `/v1/audio/transcriptions` endpoint, making it a drop-in replacement for any client expecting the OpenAI Whisper API.

### Legacy Piper TTS

The original Piper deployment used `en_US-amy-medium` as a base voice. The `deploy_raphael_tts_ubuntu.yml` playbook set up a full pipeline on the ThinkPad P53:

- **Directory**: `/opt/piper` with a Python venv containing `onnxruntime-gpu` and `numpy`.
- **Server**: A `ThreadingHTTPServer`-based Python script (`server.py`) that loads the ONNX model with `CUDAExecutionProvider`, falls back to `CPUExecutionProvider`, and uses `espeak-ng` for phoneme ID mapping.
- **Alpine variant**: `deploy_raphael_tts_alpine.yml` deploys a native Alpine build using `apk` packages (`py3-onnxruntime`, `py3-numpy`, `espeak-ng`) — zero C++ compilation required.

### Voice Fine-Tuning & Export

The `migrate-raphael-voice.yml` playbook handles the full voice migration pipeline:

1. **Find** the latest PyTorch Lightning checkpoint (`.ckpt`) on `thinkpad-p53`, excluding the base `amy-medium-base.ckpt`.
2. **Export** to ONNX via `piper.train.export_onnx`, producing `raphael.onnx` + `raphael.onnx.json`.
3. **Fetch** artifacts to `ai-master` staging (`/tmp/raphael-voice/`).
4. **Deploy** to `agx-orin` at `/opt/raphael-multimodal/tts/voices/`, restart `raphael-tts`, and verify health at `http://localhost:8880/health`.
5. **Retire** legacy services on `thinkpad-p53` and `worker-01` (stop + disable `raphael-tts`).

### GPT-SoVITS Nightly Training

The `nightly-tts-train.yml` playbook configures autonomous voice optimization on `orin-nano`:

- **Script**: `autonomous_voice_optimizer.py` deployed to `/opt/raphael-tts-dataset/train_sage/`.
- **Virtualenv**: `/opt/gpt-sovits/venv` with CUDA library paths set via `LD_LIBRARY_PATH` (CUDA 12.6, aarch64).
- **Systemd**: `raphael-tts-nightly-train.service` (type `oneshot`, user `maynard`) triggered daily at **03:00 AM** by `raphael-tts-nightly-train.timer`.
- **Sudoers**: A scoped `/etc/sudoers.d/raphael-tts-train` grants `maynard` passwordless `systemctl` control over `gpt-sovits-backend` and `raphael-tts` only.

## Deployment & Wiring

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8001` | Faster-Whisper STT | HTTP (OpenAI-compat) |
| `8880` | Kokoro TTS / Piper TTS | HTTP |

### Systemd Services

| Unit | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `orin-nano`, `agx-orin` | long-running | manual/boot |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | 03:00 timer |
| `gpt-sovits-backend` | `orin-nano` | long-running | manual/boot |

### Ansible Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-kokoro.yml` | `orin-nano` | Deploy Kokoro-82M sidecar |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper TTS + venv |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Alpine native Piper TTS |
| `migrate-raphael-voice.yml` | multi-host | Export & deploy fine-tuned voice |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS nightly training |
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` | Tier-0 service migration |

### Key Environment Variables (from `config.py`)

| Variable | Default |
|---|---|
| `STT_URL` | `http://or

---
*Curated by Raphael from Git + RAG on 2026-12-16 03:13 PM EST.*
