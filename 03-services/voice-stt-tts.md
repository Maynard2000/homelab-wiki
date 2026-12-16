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
- **`apply_raphael_dsp(audio, sr)`** — applies the DSP configuration (EQ, normalization, etc.) to raw audio arrays before encoding.

Model paths are templated via Ansible (`{{ kokoro_dir }}`), resolving to `/opt/raphael-multimodal/tts` at runtime. The service listens on port **8880** and exposes a `/health` endpoint for readiness checks.

### STT — Faster-Whisper

Configured via `config.py`:

```
STT_URL = os.getenv("STT_URL",
    f"http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions")
```

This follows the OpenAI Whisper API contract, accepting audio files and returning transcription JSON. The Orin Nano's CUDA support enables GPU-accelerated inference for low-latency transcription.

### TTS URL (Raphael Consumer)

Raphael's main application consumes TTS at:

```
TTS_URL = os.getenv("TTS_URL",
    f"http://{ORIN_NANO_HOST}:8880/v1/audio/speech")
```

This is the Kokoro-82M endpoint. The `/v1/audio/speech` path mirrors the OpenAI TTS API shape.

### Legacy Piper Deployment

Two Ansible playbooks handle the original Piper TTS:

| Playbook | Target | Method |
|---|---|---|
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | venv + `onnxruntime-gpu` |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | native `apk` packages |

Both deploy to `/opt/raphael-tts` with the `en_US-amy-medium` voice model. The Ubuntu variant creates a Python venv at `/opt/piper` with CUDA-enabled ONNX Runtime. The Alpine variant uses system packages (`py3-onnxruntime`, `py3-numpy`, `espeak-ng`) for zero-compilation deployment.

The Ubuntu playbook also deploys a `server.py` — a `ThreadingHTTPServer` that loads the ONNX model with `CUDAExecutionProvider`, uses `espeak-ng` for phoneme ID mapping, and synthesizes audio via ONNX inference.

### Voice Fine-Tuning & Migration

The `migrate-raphael-voice.yml` playbook orchestrates the full voice pipeline:

1. **Export** — finds the latest PyTorch Lightning checkpoint on `thinkpad-p53`, exports it to `raphael.onnx` via `piper.train.export_onnx`.
2. **Deploy** — copies `raphael.onnx` + `raphael.onnx.json` to `agx-orin` at `/opt/raphael-multimodal/tts/voices/`, restarts `raphael-tts`, and verifies health at `http://localhost:8880/health`.
3. **Retire** — stops and disables legacy `raphael-tts` on `thinkpad-p53` and `worker-01`.

### Nightly GPT-SoVITS Training

The `nightly-tts-train.yml` playbook configures autonomous voice optimization on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`.
- Creates a `raphael-tts-nightly-train.service` (Type=oneshot) with CUDA library paths for GPT-SoVITS.
- Grants `maynard` passwordless sudo for `gpt-sovits-backend` and `raphael-tts` service control via `/etc/sudoers.d/raphael-tts-train`.
- Activates a **03:00 AM daily timer** (`raphael-tts-nightly-train.timer`).

## Deployment & Wiring

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8001` | Faster-Whisper STT | HTTP (OpenAI-compat) |
| `8880` | Kokoro TTS / Piper TTS | HTTP (OpenAI-compat) |

### Systemd Units

| Unit | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `agx-orin` | service | manual/restart |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | 03:00 timer |
| `gpt-sovits-backend` | `orin-nano` | service | managed by optimizer |

### Key Playbooks

| Playbook | Purpose |
|---|---|
| `deploy-orin-kokoro.yml` | Deploy Kokoro-82M to Orin Nano |
| `deploy_raphael_tts_ubuntu.yml` | Legacy Piper on Ubuntu |
| `deploy_raphael_tts_alpine.yml` | Legacy Piper on Alpine |
| `migrate-raphael-voice.yml` | Export fine-tuned voice, deploy, retire legacy |
| `nightly-tts-train.yml` | GPT-SoVITS nightly training on Orin Nano |
| `migrate-tier0-to-orin-nano.yml` | Consolidate services to Orin Nano |

### Environment Variables (config.py)

| Variable | Default

---
*Curated by Raphael from Git + RAG on 2026-12-16 09:59 AM EST.*
