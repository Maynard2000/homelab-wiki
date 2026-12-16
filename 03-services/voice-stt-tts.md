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
- **`apply_raphael_dsp(audio, sr)`** — post-processes raw numpy audio arrays through the DSP config before encoding to bytes.

Model and voice paths are templated via Ansible variables (`{{ kokoro_dir }}`), resolving to `/opt/raphael-multimodal/tts` at deploy time.

### STT Endpoint

Configured in `config.py` as:

```
STT_URL = http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions
TTS_URL = http://{ORIN_NANO_HOST}:8880/v1/audio/speech
```

Both default to `orin-nano.home` and are overridable via `.env`.

### Legacy Piper Pipeline

Two Ansible playbooks deploy the original Piper stack:

| Playbook | Target | Key Detail |
|---|---|---|
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | venv + `onnxruntime-gpu` |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | native `apk` packages |

Both install `espeak-ng`, `ffmpeg`, and the `en_US-amy-medium` ONNX model. The Ubuntu variant creates a Python venv at `/opt/piper/venv` with GPU-accelerated ONNX Runtime. The Alpine variant uses system `py3-onnxruntime` for zero-compilation deployment.

### Voice Migration (`migrate-raphael-voice.yml`)

This three-play playbook handles the full voice lifecycle:

1. **Export** — finds the latest PyTorch Lightning `.ckpt` on `thinkpad-p53`, exports it to `raphael.onnx` via `piper.train.export_onnx`, and fetches artifacts to `ai-master` staging.
2. **Deploy** — copies `raphael.onnx` + `raphael.onnx.json` to `agx-orin` at `/opt/raphael-multimodal/tts/voices`, restarts `raphael-tts`, and verifies health at `http://localhost:8880/health`.
3. **Retire** — stops and disables legacy `raphael-tts` on `worker-01`.

### Nightly GPT-SoVITS Training (`nightly-tts-train.yml`)

Deploys `autonomous_voice_optimizer.py` to `orin-nano` at `/opt/raphael-tts-dataset/train_sage`. Key details:

- **Virtualenv**: `/opt/gpt-sovits/venv` (Python 3.10 with CUDA 12.6 libs).
- **Sudoers**: grants `maynard` passwordless `systemctl` control over `gpt-sovits-backend` and `raphael-tts` only.
- **Systemd**: `raphael-tts-nightly-train.service` (type `oneshot`) triggered by `raphael-tts-nightly-train.timer` at **03:00 AM daily**.
- **LD_LIBRARY_PATH** includes NVIDIA cuDSS, cuSPARSELt, and CUDA 12.6 paths for aarch64.

## Deployment & Wiring

### Ports & URLs

| Service | Port | URL Path |
|---|---|---|
| Faster-Whisper STT | `8001` | `/v1/audio/transcriptions` |
| Kokoro TTS | `8880` | `/v1/audio/speech` |
| Kokoro Health | `8880` | `/health` |

### Systemd Units

| Unit | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `orin-nano` | service | manual/boot |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | timer 03:00 |
| `gpt-sovits-backend` | `orin-nano` | service | manual/boot |

### Ansible Playbooks

| Playbook | Purpose |
|---|---|
| `deploy_raphael_tts_ubuntu.yml` | Piper TTS on Ubuntu nodes |
| `deploy_raphael_tts_alpine.yml` | Piper TTS on Alpine nodes |
| `migrate-raphael-voice.yml` | Export, deploy, retire voice |
| `nightly-tts-train.yml` | GPT-SoVITS nightly training |
| `deploy-orin-kokoro.yml` | Kokoro-82M sidecar on Orin Nano |

### Directory Layout

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/tts` | Kokoro model + DSP config |
| `/opt/piper/voices` | Piper ONNX models |
| `/opt/raphael-tts` | Legacy TTS scripts & refs |
| `/opt/raphael-tts-dataset/train_sage` | GPT-SoVITS training data |
| `/opt/gpt-sovits/venv` | GPT-SoVITS Python environment |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **STT** | Speech-to-Text —

---
*Curated by Raphael from Git + RAG on 2026-12-16 06:46 PM EST.*
