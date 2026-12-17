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

- **`_kokoro`** — a `Kokoro` instance initialized from `kokoro-v1.0.onnx` and `voices-v1.0.bin` on first call to `get_engine()`.
- **`_dsp`** — a dict loaded from `raphael_dsp.json` on first call to `get_dsp()`.
- **`apply_raphael_dsp(audio, sr)`** — post-processes raw numpy audio arrays using the DSP config (equalization, normalization, etc.) before encoding to bytes.

The endpoint is exposed at `TTS_URL` (`http://orin-nano:8880/v1/audio/speech`), matching the OpenAI TTS API shape so Raphael's core code can swap engines transparently.

### STT Endpoint

Faster-Whisper runs on port `8001` and exposes `/v1/audio/transcriptions`. The URL is set via the `STT_URL` environment variable in `config.py`, defaulting to `http://orin-nano.home:8001/v1/audio/transcriptions`.

### Legacy Piper TTS

The original Piper deployment used `en_US-amy-medium` as a base voice. A fine-tuned "Raphael" checkpoint was trained on the ThinkPad P53 using PyTorch Lightning, exported to ONNX via `piper.train.export_onnx`, and deployed to `agx-orin` at `/opt/raphael-multimodal/tts/voices/raphael.onnx`. The legacy `raphael-tts` systemd service on `agx-orin` still serves on port `8880` but has been superseded by Kokoro on the Orin Nano.

### GPT-SoVITS Nightly Training

An autonomous voice optimizer runs nightly on `orin-nano` to refine TTS quality. The playbook `nightly-tts-train.yml` deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/` and configures a systemd oneshot service (`raphael-tts-nightly-train.service`) triggered by a daily timer at **03:00 AM**. The service uses a dedicated virtualenv at `/opt/gpt-sovits/venv` with CUDA library paths configured via `LD_LIBRARY_PATH`.

## Deployment & Wiring

### Ports & URLs

| Variable | Default URL | Purpose |
|---|---|---|
| `STT_URL` | `http://orin-nano:8001/v1/audio/transcriptions` | Whisper STT |
| `TTS_URL` | `http://orin-nano:8880/v1/audio/speech` | Kokoro TTS |

### Systemd Services

| Service | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `agx-orin` | long-running | boot |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | 03:00 timer |
| `gpt-sovits-backend` | `orin-nano` | long-running | manual/nightly |

### Ansible Playbooks

| Playbook | Target | Role |
|---|---|---|
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Initial Piper setup |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Native Alpine Piper |
| `migrate-raphael-voice.yml` | `thinkpad-p53` → `agx-orin` | Export & deploy fine-tuned voice |
| `deploy-orin-kokoro.yml` | `orin-nano` | Deploy Kokoro-82M sidecar |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS nightly training |

### Sudoers for Nightly Training

The `nightly-tts-train.yml` playbook grants `maynard` passwordless `systemctl` control over `gpt-sovits-backend` and `raphael-tts` only, via `/etc/sudoers.d/raphael-tts-train`. This allows the autonomous optimizer to restart services after training without full sudo access.

### Voice Migration Flow

1. **Train** on `thinkpad-p53` using PyTorch Lightning (`.ckpt` checkpoints).
2. **Export** latest checkpoint to `raphael.onnx` + `raphael.onnx.json`.
3. **Fetch** artifacts to `ai-master` staging (`/tmp/raphael-voice/`).
4. **Deploy** to `agx-orin` at `/opt/raphael-multimodal/tts/voices/`.
5. **Restart** `raphael-tts` and verify health at `http://localhost:8880/health`.
6. **Retire** legacy services on `worker-01` and `thinkpad-p53`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Meaning |
|---|---|
| **STT** | Speech-to-Text — converting audio to written text |
| **TTS** | Text-to-Speech — converting written text to spoken audio |
| **ONNX** | Open Neural Network Exchange — a portable model format for inference |
| **DSP** | Digital Signal Processing — post-processing audio (EQ, normalization) |
| **CUDA** | NVIDIA's parallel computing platform for GPU acceleration |
| **FastAPI** | A modern Python web framework for building APIs |
|

---
*Curated by Raphael from Git + RAG on 2026-12-17 05:58 AM EST.*
