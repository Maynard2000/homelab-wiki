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
- **`apply_raphael_dsp(audio, sr)`** — applies the DSP configuration (EQ, normalization, etc.) to the raw numpy audio array before encoding to bytes.

Model paths are templated via Ansible (`{{ kokoro_dir }}`), resolving to `/opt/raphael-multimodal/tts` on the Orin Nano.

### STT Endpoint

Configured via `config.py`:

```
STT_URL = http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions
TTS_URL = http://{ORIN_NANO_HOST}:8880/v1/audio/speech
```

Both use the `orin-nano.home` hostname by default, overridable via `.env`.

### Legacy Piper TTS

Deployed via `deploy_raphael_tts_ubuntu.yml` (ThinkPad P53) and `deploy_raphael_tts_alpine.yml` (Alpine worker nodes). The Ubuntu variant creates a Python venv at `/opt/piper/venv` with `onnxruntime-gpu`, downloads the `en_US-amy-medium` model, and runs a `ThreadingHTTPServer` that uses `espeak-ng` for phoneme ID mapping and ONNX Runtime with `CUDAExecutionProvider` for inference. The Alpine variant uses native `apk` packages (`py3-onnxruntime`, `py3-numpy`, `espeak-ng`) for zero-compilation deployment.

### Voice Migration Pipeline

The `migrate-raphael-voice.yml` playbook orchestrates a three-host workflow:

1. **thinkpad-p53** — finds the latest PyTorch Lightning `.ckpt`, exports it to `raphael.onnx` via `piper.train.export_onnx`, then stops/disables the legacy `raphael-tts` service.
2. **agx-orin** — receives `raphael.onnx` + `raphael.onnx.json` into `/opt/raphael-multimodal/tts/voices`, restarts `raphael-tts`, and verifies health at `http://localhost:8880/health`.
3. **worker-01** — stops and disables any remaining legacy `raphael-tts` service.

### Nightly GPT-SoVITS Training

The `nightly-tts-train.yml` playbook deploys an autonomous voice optimizer on `orin-nano`:

- **Script**: `autonomous_voice_optimizer.py` at `/opt/raphael-tts-dataset/train_sage/`
- **Virtualenv**: `/opt/gpt-sovits/venv`
- **Systemd service**: `raphael-tts-nightly-train.service` (type `oneshot`, user `maynard`)
- **Timer**: `raphael-tts-nightly-train.timer` fires daily at **03:00 AM**
- **Sudoers**: `/etc/sudoers.d/raphael-tts-train` grants passwordless `systemctl` control for `gpt-sovits-backend` and `raphael-tts` only

The `LD_LIBRARY_PATH` is explicitly set to include CUDA 12.6 libraries, cuDSS, cuSPARSELt, and NVIDIA aarch64 paths for GPU-accelerated training on the ARM platform.

## Deployment & Wiring

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8001` | Faster-Whisper STT | HTTP (OpenAI-compat) |
| `8880` | Kokoro TTS / Piper TTS | HTTP |

### Systemd Units

| Unit | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `orin-nano`, `agx-orin` | service | manual/boot |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | timer (03:00) |
| `gpt-sovits-backend` | `orin-nano` | service | manual/boot |

### Key Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-kokoro.yml` | `orin-nano` | Deploy Kokoro-82M sidecar |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper TTS + venv |
| `deploy_raphael_tts_alpine.yml` | Alpine workers | Native Alpine Piper TTS |
| `migrate-raphael-voice.yml` | p53 → agx-orin | Export & deploy fine-tuned voice |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS nightly training |
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` | Tier-0 service migration |

### Directory Layout (Orin Nano)

| Path | Contents |
|---|---|
| `/opt/raphael-multimodal/tts/` | Kokoro server + models |
| `/opt/raphael-tts-dataset/train_sage/` | GPT-SoVITS training scripts |
| `/opt/gpt-sovits/venv/` | GPT-SoVITS Python venv |

## Learning Corner: Ac

---
*Curated by Raphael from Git + RAG on 2026-12-19 12:55 PM EST.*
