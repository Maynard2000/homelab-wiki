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
- **`apply_raphael_dsp(audio, sr)`** — applies the DSP configuration to raw audio arrays before encoding.

Model artifacts are templated via Ansible variables (`{{ kokoro_dir }}`) and deployed by `deploy-orin-kokoro.yml`.

### STT Endpoint

`STT_URL` is defined in `config.py` as `http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions`. The endpoint follows the OpenAI Whisper API contract, accepting audio uploads and returning transcription JSON.

### TTS Endpoint

`TTS_URL` resolves to `http://{ORIN_NANO_HOST}:8880/v1/audio/speech`, serving synthesized audio from the Kokoro engine.

### Legacy Piper Pipeline

Two Ansible playbooks handle the original Piper deployment:

| Playbook | Target | Notes |
|---|---|---|
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Full venv + `onnxruntime-gpu` |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Native `apk` packages, no C++ build |

Both install `espeak-ng` for phoneme conversion, download `en_US-amy-medium.onnx` + `.json` from HuggingFace, and deploy a Python HTTP server (`server.py`) that runs ONNX inference with `CUDAExecutionProvider` fallback to CPU.

### Voice Fine-Tuning & Export

The `migrate-raphael-voice.yml` playbook orchestrates the full voice migration:

1. **Export** — finds the latest `.ckpt` from PyTorch Lightning on `thinkpad-p53`, runs `piper.train.export_onnx` to produce `raphael.onnx`.
2. **Deploy** — copies the ONNX model + config to `agx-orin` at `/opt/raphael-multimodal/tts/voices/`, restarts `raphael-tts`, and verifies health at `http://localhost:8880/health`.
3. **Retire** — stops and disables legacy `raphael-tts` on `thinkpad-p53` and `worker-01`.

### GPT-SoVITS Nightly Training

The `nightly-tts-train.yml` playbook configures autonomous voice optimization on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`.
- Creates a systemd oneshot service (`raphael-tts-nightly-train.service`) with `LD_LIBRARY_PATH` pointing to CUDA 12.6 and GPT-SoVITS venv libraries.
- Grants `maynard` passwordless `systemctl` control for `gpt-sovits-backend` and `raphael-tts` only (via `/etc/sudoers.d/raphael-tts-train`).
- Activates a daily timer at **03:00 AM** to trigger training runs.

## Deployment & Wiring

### Ports

| Port | Service | Protocol |
|---|---|---|
| `8001` | Faster-Whisper STT | HTTP |
| `8880` | Kokoro / Piper TTS | HTTP |

### Systemd Services

| Unit | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `orin-nano` | long-running | Manual/boot |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | Timer (03:00) |
| `gpt-sovits-backend` | `orin-nano` | long-running | Manual/boot |

### Key Playbooks

| Playbook | Purpose |
|---|---|
| `deploy-orin-kokoro.yml` | Deploy Kokoro-82M sidecar to Orin Nano |
| `deploy_raphael_tts_ubuntu.yml` | Legacy Piper TTS on Ubuntu nodes |
| `deploy_raphael_tts_alpine.yml` | Legacy Piper TTS on Alpine nodes |
| `migrate-raphael-voice.yml` | Export fine-tuned voice, deploy, retire legacy |
| `nightly-tts-train.yml` | GPT-SoVITS autonomous nightly training |
| `migrate-tier0-to-orin-nano.yml` | Consolidate services to Orin Nano |

### Environment Variables (config.py)

- `STT_URL` — Faster-Whisper transcription endpoint (port `8001`)
- `TTS_URL` — Kokoro/Piper speech synthesis endpoint (port `8880`)
- `ORIN_NANO_HOST` — resolves to `orin-nano.home` by default

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio. |
| **ONNX** | Open Neural Network Exchange — an open format for representing trained ML models so they can run across different frameworks and hardware. |
| **DSP** | Digital Signal Processing — mathematical manipulation of audio (equalization, normalization, filtering

---
*Curated by Raphael from Git + RAG on 2026-12-18 06:22 PM EST.*
