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

Model paths are templated via Ansible (`{{ kokoro_dir }}`), resolving to `/opt/raphael-multimodal/tts` at deploy time.

### STT Endpoint

Configured in `config.py`:

```
STT_URL = http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions
TTS_URL = http://{ORIN_NANO_HOST}:8880/v1/audio/speech
```

Both use the `orin-nano.home` hostname by default, overridable via environment variables.

### Legacy Piper TTS

Deployed via `deploy_raphael_tts_ubuntu.yml` and `deploy_raphael_tts_alpine.yml`. The Ubuntu variant installs `onnxruntime-gpu` in a venv at `/opt/piper`, downloads the `en_US-amy-medium` ONNX model, and runs a `ThreadingHTTPServer` with CUDA execution provider fallback to CPU. The Alpine variant uses native `py3-onnxruntime` packages (zero C++ compilation). Both create the directory structure under `/opt/raphael-tts` with `models/`, `refs/`, `output/`, and `scripts/` subdirectories.

### Voice Migration Pipeline

The `migrate-raphael-voice.yml` playbook handles the full lifecycle:

1. **Export** — finds the latest `.ckpt` from PyTorch Lightning on `thinkpad-p53`, exports to `raphael.onnx` via `piper.train.export_onnx`.
2. **Deploy** — copies `raphael.onnx` + `raphael.onnx.json` to `agx-orin:/opt/raphael-multimodal/tts/voices/`, restarts `raphael-tts`, and verifies health at `http://localhost:8880/health`.
3. **Retire** — stops and disables legacy `raphael-tts` on `thinkpad-p53` and `worker-01`.

### Nightly GPT-SoVITS Training

Deployed via `nightly-tts-train.yml` to `orin-nano`. The `autonomous_voice_optimizer.py` script runs from `/opt/raphael-tts-dataset/train_sage/` using the venv at `/opt/gpt-sovits/venv`. It requires CUDA library paths for `cudss`, `cusparselt`, and `cuda-12.6`.

## Deployment & Wiring

### Ports & URLs

| Service | Port | Endpoint |
|---|---|---|
| Faster-Whisper STT | `8001` | `/v1/audio/transcriptions` |
| Kokoro TTS | `8880` | `/v1/audio/speech` |
| Kokoro Health | `8880` | `/health` |

### Systemd Services

| Unit | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `orin-nano` | `simple` | Manual/boot |
| `raphael-tts-nightly-train` | `orin-nano` | `oneshot` | Timer (03:00) |
| `gpt-sovits-backend` | `orin-nano` | `simple` | Manual/boot |

The nightly training service runs as user `maynard` with `LD_LIBRARY_PATH` pointing to CUDA 12.6 aarch64 libraries. A sudoers rule at `/etc/sudoers.d/raphael-tts-train` grants passwordless `systemctl` control over `gpt-sovits-backend` and `raphael-tts` only.

### Key Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-kokoro.yml` | `orin-nano` | Deploy Kokoro sidecar |
| `migrate-raphael-voice.yml` | `p53` → `agx-orin` | Export & deploy fine-tuned voice |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS nightly training |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper TTS (Ubuntu) |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Legacy Piper TTS (Alpine) |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **STT** | Speech-to-Text — converting spoken audio into written text |
| **TTS** | Text-to-Speech — converting written text into spoken audio |
| **ONNX** | Open Neural Network Exchange — an open format for representing ML models that runs across different frameworks and hardware |
| **DSP** | Digital Signal Processing — algorithmic manipulation of audio (equalization, normalization, filtering) |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's platform for GPU-accelerated computing |
| **FastAPI** | A modern Python web framework for building APIs, chosen here for its async support and automatic docs |
| **PyTorch Lightning** |

---
*Curated by Raphael from Git + RAG on 2026-12-16 04:01 AM EST.*
