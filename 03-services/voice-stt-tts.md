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

Model paths are templated via Ansible (`{{ kokoro_dir }}`), resolving to `/opt/raphael-multimodal/tts` at deploy time.

### STT Endpoint

Configured in `config.py` as:

```
STT_URL = http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions
TTS_URL = http://{ORIN_NANO_HOST}:8880/v1/audio/speech
```

Both resolve to `orin-nano.home` by default. The TTS endpoint follows the OpenAI `/v1/audio/speech` convention, making it a drop-in replacement for cloud TTS APIs.

### Legacy Piper Pipeline

Two Ansible playbooks handle the original Piper deployment:

| Playbook | Target | Key Detail |
|---|---|---|
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Full venv + `onnxruntime-gpu` |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Native `apk` packages, no C++ build |

Both download `en_US-amy-medium.onnx` + `.json` from HuggingFace (base64-encoded URLs to avoid clipboard stripping), create the `/opt/raphael-tts` directory tree, and deploy a Python HTTP server or synthesis wrapper. The Ubuntu variant runs a `ThreadingHTTPServer` with CUDAExecutionProvider; the Alpine variant uses `py3-onnxruntime` with `espeak-ng` for phoneme conversion.

### Voice Migration & Retirement

The `migrate-raphael-voice.yml` playbook orchestrates a three-host workflow:

1. **thinkpad-p53** — finds the latest Lightning `.ckpt`, exports it to `raphael.onnx` via `piper.train.export_onnx`, fetches artifacts to `/tmp/raphael-voice/`.
2. **agx-orin** — copies `raphael.onnx` + `.json` to `/opt/raphael-multimodal/tts/voices/`, restarts `raphael-tts`, verifies health at `localhost:8880/health`.
3. **worker-01** — stops and disables the legacy `raphael-tts` service.

### Nightly GPT-SoVITS Training

The `nightly-tts-train.yml` playbook deploys an autonomous voice optimizer on `orin-nano`:

- **Script**: `autonomous_voice_optimizer.py` at `/opt/raphael-tts-dataset/train_sage/`.
- **Venv**: `/opt/gpt-sovits/venv` with CUDA library paths set via `LD_LIBRARY_PATH`.
- **Sudoers**: `/etc/sudoers.d/raphael-tts-train` grants `maynard` passwordless `systemctl` control over `gpt-sovits-backend` and `raphael-tts` only.
- **Systemd**: `raphael-tts-nightly-train.service` (type `oneshot`) triggered by `raphael-tts-nightly-train.timer` at **03:00 AM daily**.

## Deployment & Wiring

### Ports

| Port | Service | Protocol |
|---|---|---|
| `8001` | Faster-Whisper STT | HTTP (OpenAI-compat) |
| `8880` | Kokoro TTS / legacy Piper | HTTP (OpenAI-compat) |

### Systemd Units

| Unit | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `orin-nano`, `agx-orin` | long-running | Manual/boot |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | Timer (03:00) |
| `gpt-sovits-backend` | `orin-nano` | long-running | Manual/boot |

### Key Playbooks

| Playbook | Purpose |
|---|---|
| `deploy-orin-kokoro.yml` | Deploy Kokoro sidecar to Orin Nano |
| `deploy_raphael_tts_ubuntu.yml` | Legacy Piper on Ubuntu (P53) |
| `deploy_raphael_tts_alpine.yml` | Legacy Piper on Alpine (worker-01) |
| `migrate-raphael-voice.yml` | Export fine-tuned voice, deploy, retire legacy |
| `nightly-tts-train.yml` | GPT-SoVITS nightly training on Orin Nano |
| `migrate-tier0-to-orin-nano.yml` | Consolidate services to Orin Nano |

### Environment Variables

All voice endpoints are configurable via `.env` or environment overrides:

- `STT_URL` — Faster-Whisper transcription endpoint
- `TTS_URL` — Kokoro/Piper speech synthesis endpoint
- `ORIN_NANO_HOST` — defaults to `orin-nano.home`

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **STT** | Speech-to-Text — converting spoken audio into written text. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 05:03 PM EST.*
