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

- **`_kokoro`** — instantiated on first call via `Kokoro(MODEL_PATH, VOICES_PATH)`, loading the ONNX model and voice bank.
- **`_dsp`** — a JSON dict from `raphael_dsp.json` controlling post-processing (EQ, normalization, etc.).
- **`apply_raphael_dsp(audio, sr)`** — applies the DSP chain to raw numpy audio before encoding to bytes.

Model artifacts are templated via Ansible variables (`{{ kokoro_dir }}`), deployed by `deploy-orin-kokoro.yml`.

### STT Endpoint

Configured in `config.py` as:

```
STT_URL = http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions
TTS_URL = http://{ORIN_NANO_HOST}:8880/v1/audio/speech
```

Both resolve to `orin-nano.home` by default. The STT service exposes an OpenAI-compatible `/v1/audio/transcriptions` endpoint, making it a drop-in replacement for any client expecting the OpenAI Whisper API.

### Legacy Piper Pipeline

The original Piper deployment used two Ansible playbooks:

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Full venv + GPU ONNX runtime |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Native Alpine apk packages |

Both install `espeak-ng` for phoneme generation, download `en_US-amy-medium.onnx` + `.json` config, and deploy a Python HTTP server at `/opt/piper/server.py` (Ubuntu) or `/opt/raphael-tts/scripts/raphael_speak.py` (Alpine). The Ubuntu variant uses `CUDAExecutionProvider` for GPU acceleration; the Alpine variant relies on CPU-only `py3-onnxruntime`.

### Voice Migration & Fine-Tuning

The `migrate-raphael-voice.yml` playbook orchestrates a three-host pipeline:

1. **thinkpad-p53** — finds the latest PyTorch Lightning `.ckpt`, exports it to `raphael.onnx` via `piper.train.export_onnx`, fetches artifacts to the control node.
2. **agx-orin** — receives `raphael.onnx` + `raphael.onnx.json` into `/opt/raphael-multimodal/tts/voices`, restarts `raphael-tts`, and verifies health at `http://localhost:8880/health`.
3. **worker-01** — stops and disables the legacy `raphael-tts` service (cleanup).

### GPT-SoVITS Nightly Training

Deployed by `nightly-tts-train.yml` on `orin-nano`:

- **Script**: `/opt/raphael-tts-dataset/train_sage/autonomous_voice_optimizer.py`
- **Venv**: `/opt/gpt-sovits/venv`
- **Systemd service**: `raphael-tts-nightly-train.service` (type `oneshot`)
- **Timer**: `raphael-tts-nightly-train.timer` — fires daily at **03:00 AM**
- **Sudoers**: `maynard` gets passwordless `systemctl` control over `gpt-sovits-backend` and `raphael-tts` only

The `LD_LIBRARY_PATH` is explicitly set to include CUDA 12.6 libraries for aarch64, cuDSS, and cuSPARSELT — critical for GPU-accelerated training on the Orin Nano's ARM architecture.

## Deployment & Wiring

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8001` | Faster-Whisper STT | HTTP (OpenAI-compat) |
| `8880` | Kokoro TTS / Piper TTS | HTTP |

### Systemd Units

| Unit | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `orin-nano`, `agx-orin` | service | Manual/boot |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | Timer (03:00) |
| `raphael-tts-nightly-train.timer` | `orin-nano` | timer | Daily |
| `gpt-sovits-backend` | `orin-nano` | service | Managed by optimizer |

### Key Playbooks

| Playbook | Role |
|---|---|
| `deploy-orin-kokoro.yml` | Deploy Kokoro-82M sidecar to Orin Nano |
| `deploy_raphael_tts_ubuntu.yml` | Legacy Piper on Ubuntu (P53) |
| `deploy_raphael_tts_alpine.yml` | Legacy Piper on Alpine (worker-01) |
| `migrate-raphael-voice.yml` | Export fine-tuned voice, deploy to AGX Orin |
| `nightly-tts-train.yml` | GPT-SoVITS autonomous training on Orin Nano |
| `migrate-tier0-to-orin-nano.yml` | Consolidate services to Orin Nano |

### Environment Variables (config.py)

```python
STT_URL = "http://orin-nano.home:8001/v1/audio/transcriptions"
TTS_URL = "http://orin-nano.home:8880/v1/audio/speech"
```

Both are over

---
*Curated by Raphael from Git + RAG on 2026-12-17 02:03 PM EST.*
