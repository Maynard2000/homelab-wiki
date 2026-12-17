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

Configured in `config.py`:

```
STT_URL = http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions
TTS_URL = http://{ORIN_NANO_HOST}:8880/v1/audio/speech
```

Both resolve to `orin-nano.home` by default. The STT service exposes an OpenAI-compatible `/v1/audio/transcriptions` endpoint, making it a drop-in replacement for any client expecting the OpenAI Whisper API format.

### Legacy Piper Deployment

Two Ansible playbooks handle the original Piper TTS:

| Playbook | Target | Key Detail |
|---|---|---|
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | venv + `onnxruntime-gpu` |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | native `apk` packages |

Both download `en_US-amy-medium.onnx` + `.json` from HuggingFace (base64-encoded URLs to prevent clipboard stripping), create `/opt/raphael-tts/` with `models/`, `refs/`, `output/`, and `scripts/` subdirectories, and deploy a Python HTTP server (`server.py`) that runs ONNX inference with `CUDAExecutionProvider` fallback to `CPUExecutionProvider`. The Ubuntu variant uses `espeak-ng` for phoneme ID mapping; the Alpine variant uses native `py3-onnxruntime` to avoid C++ compilation.

### Voice Migration Pipeline

`migrate-raphael-voice.yml` orchestrates a three-host workflow:

1. **thinkpad-p53** — finds the latest PyTorch Lightning `.ckpt` (excluding the base `amy-medium-base.ckpt`), exports it to `raphael.onnx` via `piper.train.export_onnx`, and fetches the artifacts to `ai-master` staging at `/tmp/raphael-voice/`.
2. **agx-orin** — copies `raphael.onnx` + `raphael.onnx.json` to `/opt/raphael-multimodal/tts/voices/`, restarts `raphael-tts`, and verifies health at `http://localhost:8880/health`.
3. **worker-01** — stops and disables the legacy `raphael-tts` service (cleanup).

### Nightly GPT-SoVITS Training

`nightly-tts-train.yml` deploys an autonomous voice optimizer to `orin-nano`:

- **Script**: `autonomous_voice_optimizer.py` at `/opt/raphael-tts-dataset/train_sage/`
- **Virtualenv**: `/opt/gpt-sovits/venv`
- **Sudoers**: grants `maynard` passwordless `systemctl` control over `gpt-sovits-backend` and `raphael-tts` only
- **Systemd**: `raphael-tts-nightly-train.service` (type `oneshot`) with `LD_LIBRARY_PATH` pointing to CUDA 12.6 aarch64 libs, triggered daily at 03:00 via `raphael-tts-nightly-train.timer`

## Deployment & Wiring

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8001` | Faster-Whisper STT | HTTP (OpenAI-compat) |
| `8880` | Kokoro TTS / legacy Piper | HTTP |

### Systemd Units

| Unit | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `agx-orin` | long-running | manual/restart |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | timer (03:00) |
| `gpt-sovits-backend` | `orin-nano` | long-running | manual/restart |

### Ansible Playbook Summary

| Playbook | Purpose |
|---|---|
| `deploy_raphael_tts_ubuntu.yml` | Initial Piper TTS on Ubuntu |
| `deploy_raphael_tts_alpine.yml` | Initial Piper TTS on Alpine |
| `migrate-raphael-voice.yml` | Export fine-tuned voice, deploy to AGX Orin |
| `deploy-orin-kokoro.yml` | Deploy Kokoro-82M sidecar to Orin Nano |
| `nightly-tts-train.yml` | GPT-SoVITS nightly training on Orin Nano |

### Key File Paths

| Path | Host | Contents |
|---|---|---|
| `/opt/raphael-multimodal/tts/` | `orin-nano` | Kokoro server + models |
| `/opt/raphael-tts/` | `thinkpad-p53` | Piper training + refs |
| `/opt/piper/` | `thinkpad-p53` | Piper venv + voices |
| `/opt/gpt

---
*Curated by Raphael from Git + RAG on 2026-12-17 11:33 AM EST.*
