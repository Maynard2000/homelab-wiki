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

Model paths are templated via Ansible (`{{ kokoro_dir }}`) and resolve to `/opt/raphael-multimodal/tts/`. The service listens on port **8880** and exposes a `/health` endpoint for readiness checks.

### STT — Faster-Whisper

Configured via `config.py`:

```
STT_URL = os.getenv("STT_URL",
    f"http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions")
```

This follows the OpenAI Whisper API contract, making it a drop-in replacement for any client expecting that schema.

### TTS URL (Raphael's config)

```
TTS_URL = os.getenv("TTS_URL",
    f"http://{ORIN_NANO_HOST}:8880/v1/audio/speech")
```

Both STT and TTS resolve through `ORIN_NANO_HOST` (default `orin-nano.home`), keeping the pipeline self-contained on a single GPU node.

### Legacy Piper Deployment

Two Ansible playbooks handle the original Piper stack:

| Playbook | Target | Key Detail |
|---|---|---|
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | venv + `onnxruntime-gpu` |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | native `apk` packages |

Both download `en_US-amy-medium.onnx` + `.json` from HuggingFace (base64-encoded URLs to prevent terminal path stripping), create `/opt/raphael-tts/` with `models/`, `refs/`, `output/`, and `scripts/` subdirectories, and deploy a Python HTTP server using `onnxruntime` with `CUDAExecutionProvider` fallback to CPU. The Ubuntu variant uses `espeak-ng` for phoneme ID mapping; the Alpine variant uses native `py3-onnxruntime` to avoid C++ compilation.

### Voice Migration Playbook

`migrate-raphael-voice.yml` orchestrates a three-host workflow:

1. **thinkpad-p53** — finds the latest Lightning `.ckpt`, exports to `raphael.onnx` via `piper.train.export_onnx`, fetches artifacts to `ai-master` staging.
2. **agx-orin** — copies `raphael.onnx` + `.json` to `/opt/raphael-multimodal/tts/voices/`, restarts `raphael-tts`, verifies `/health` returns 200.
3. **worker-01** — stops and disables legacy `raphael-tts` service.

### Nightly GPT-SoVITS Training

`nightly-tts-train.yml` deploys an autonomous voice optimizer to `orin-nano`:

- **Script**: `autonomous_voice_optimizer.py` at `/opt/raphael-tts-dataset/train_sage/`
- **Virtualenv**: `/opt/gpt-sovits/venv`
- **LD_LIBRARY_PATH**: includes CUDA 12.6, cuDSS, cuSPARSELt, and CUPTI paths for aarch64
- **Sudoers**: `maynard` gets passwordless `systemctl` control for `gpt-sovits-backend` and `raphael-tts` only
- **Systemd**: `raphael-tts-nightly-train.service` (Type=oneshot) paired with a timer firing daily at **03:00 AM**

## Deployment & Wiring

### Ports

| Port | Service | Protocol |
|---|---|---|
| `8001` | Faster-Whisper STT | HTTP (OpenAI-compat) |
| `8880` | Kokoro TTS / legacy Piper | HTTP |

### Systemd Units

| Unit | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `orin-nano` | long-running | manual/boot |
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
| `migrate-tier0-to-orin-nano.yml` | Consolidate tier-0 services to Orin Nano |

### Environment Variables (config.py)

| Variable | Default |
|---|---|
| `STT_URL` | `http://orin-nano.home:8001/v1/audio/transcriptions` |

---
*Curated by Raphael from Git + RAG on 2026-12-16 12:04 AM EST.*
