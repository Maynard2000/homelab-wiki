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

Both resolve to `orin-nano.home` by default. The TTS endpoint exposes an OpenAI-compatible `/v1/audio/speech` route.

### Legacy Piper Deployment

Two Ansible playbooks handle the original Piper stack:

| Playbook | Target | Key Detail |
|---|---|---|
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | venv + `onnxruntime-gpu` |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | native `apk` packages |

Both download `en_US-amy-medium.onnx` + `.json` from HuggingFace (base64-encoded URLs to prevent clipboard stripping), install `espeak-ng` for phonemization, and deploy a Python HTTP server at `/opt/piper/server.py` (Ubuntu) or `/opt/raphael-tts/scripts/raphael_speak.py` (Alpine). The Ubuntu server uses `CUDAExecutionProvider` with CPU fallback.

### Voice Migration Pipeline

The `migrate-raphael-voice.yml` playbook orchestrates a three-host workflow:

1. **thinkpad-p53** — finds the latest PyTorch Lightning `.ckpt`, exports it to `raphael.onnx` via `piper.train.export_onnx`, fetches artifacts to `ai-master` staging.
2. **agx-orin** — copies `raphael.onnx` + `.json` to `/opt/raphael-multimodal/tts/voices`, restarts `raphael-tts`, verifies health at `localhost:8880/health`.
3. **worker-01** — stops and disables the legacy `raphael-tts` service.

### Nightly GPT-SoVITS Training

The `nightly-tts-train.yml` playbook deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage` on `orin-nano`. It creates a `Type=oneshot` systemd service (`raphael-tts-nightly-train.service`) triggered by a daily 03:00 timer. The service runs under user `maynard` with a scoped sudoers rule allowing passwordless `systemctl` control of only `gpt-sovits-backend` and `raphael-tts`. CUDA library paths are set via `LD_LIBRARY_PATH` pointing into the GPT-SoVITS venv and system CUDA 12.6.

## Deployment & Wiring

### Ports & Endpoints

| Port | Service | Protocol |
|---|---|---|
| `8001` | Faster-Whisper STT | HTTP (OpenAI-compat) |
| `8880` | Kokoro / Piper TTS | HTTP (OpenAI-compat) |

### Systemd Services

| Unit | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `orin-nano`, `agx-orin` | long-running | manual/boot |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | 03:00 timer |
| `gpt-sovits-backend` | `orin-nano` | long-running | manual/boot |

### Key Playbooks

| Playbook | Purpose |
|---|---|
| `deploy-orin-kokoro.yml` | Deploy Kokoro sidecar to Orin Nano |
| `deploy_raphael_tts_ubuntu.yml` | Legacy Piper on Ubuntu nodes |
| `deploy_raphael_tts_alpine.yml` | Legacy Piper on Alpine nodes |
| `migrate-raphael-voice.yml` | Export fine-tuned voice, deploy to AGX Orin |
| `nightly-tts-train.yml` | GPT-SoVITS nightly training on Orin Nano |
| `migrate-tier0-to-orin-nano.yml` | Consolidate services to Orin Nano |

### Environment Variables

All voice endpoints are driven from `config.py` via environment variables with sensible defaults:

- `STT_URL` — transcription endpoint (defaults to `orin-nano.home:8001`)
- `TTS_URL` — speech synthesis endpoint (defaults to `orin-nano.home:8880`)
- `ORIN_NANO_HOST` — hostname override (defaults to `orin-nano.home`)

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio. |
| **ONNX**

---
*Curated by Raphael from Git + RAG on 2026-12-18 09:24 AM EST.*
