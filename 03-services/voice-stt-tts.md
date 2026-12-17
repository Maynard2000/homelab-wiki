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

- **`_kokoro`** — instantiated on first request via `Kokoro(MODEL_PATH, VOICES_PATH)`, loading `kokoro-v1.0.onnx` and `voices-v1.0.bin`.
- **`_dsp`** — loaded from `raphael_dsp.json`, a custom post-processing configuration applied to raw audio arrays before encoding.
- **`apply_raphael_dsp(audio, sr)`** — takes a NumPy audio array and sample rate, applies the DSP chain, and returns encoded bytes.

The service listens on port **8880** and exposes `/v1/audio/speech` (referenced by `TTS_URL` in `config.py`) plus a `/health` endpoint used by Ansible playbooks for post-deploy verification.

### STT — Faster-Whisper

Faster-Whisper runs on `orin-nano:8001` and exposes an OpenAI-compatible `/v1/audio/transcriptions` endpoint. The URL is configured via the `STT_URL` environment variable in `config.py`, defaulting to `http://orin-nano.home:8001/v1/audio/transcriptions`.

### Legacy Piper TTS

The original Piper deployment used `en_US-amy-medium` as the base voice model. Two Ansible playbooks handled deployment:

- **`deploy_raphael_tts_ubuntu.yml`** — targets Ubuntu nodes (default: `thinkpad-p53`). Installs `onnxruntime-gpu` in a venv at `/opt/piper`, downloads the ONNX model and config, and deploys a `server.py` that uses `CUDAExecutionProvider` with CPU fallback. Phonemization is handled by `espeak-ng`.
- **`deploy_raphael_tts_alpine.yml`** — targets Alpine-based worker nodes (default: `worker-01`). Uses `apk` packages (`py3-onnxruntime`, `py3-numpy`, `espeak-ng`) for zero-compilation deployment to `/opt/raphael-tts`.

Both playbooks create a standard directory layout: `models/`, `refs/`, `output/`, and `scripts/`.

### Voice Fine-Tuning & Migration

The **`migrate-raphael-voice.yml`** playbook orchestrates the full voice migration in three stages:

1. **Export on `thinkpad-p53`** — finds the latest PyTorch Lightning `.ckpt` checkpoint, exports it to `raphael.onnx` via `piper.train.export_onnx`, and fetches the artifacts to the Ansible control node.
2. **Deploy to `agx-orin`** — copies `raphael.onnx` and `raphael.onnx.json` to `/opt/raphael-multimodal/tts/voices/`, restarts the `raphael-tts` systemd service, and verifies health at `http://localhost:8880/health`.
3. **Retire legacy** — stops and disables `raphael-tts` on `worker-01`.

### Nightly GPT-SoVITS Training

The **`nightly-tts-train.yml`** playbook configures autonomous voice optimization on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`.
- Creates a sudoers rule (`/etc/sudoers.d/raphael-tts-train`) granting `maynard` passwordless `systemctl` control over `gpt-sovits-backend` and `raphael-tts` only.
- Installs a **`Type=oneshot`** systemd service (`raphael-tts-nightly-train.service`) with CUDA library paths configured via `LD_LIBRARY_PATH`.
- Activates a **daily 03:00 AM timer** (`raphael-tts-nightly-train.timer`) to trigger training.

## Deployment & Wiring

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8001` | Faster-Whisper STT | HTTP |
| `8880` | Kokoro TTS / Piper TTS | HTTP |

### Key Environment Variables (`config.py`)

| Variable | Default |
|---|---|
| `STT_URL` | `http://orin-nano.home:8001/v1/audio/transcriptions` |
| `TTS_URL` | `http://orin-nano.home:8880/v1/audio/speech` |

### Systemd Services

| Unit | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `orin-nano` | long-running | manual / boot |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | 03:00 timer |
| `gpt-sovits-backend` | `orin-nano` | long-running | manual / boot |

### Ansible Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper TTS setup |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Alpine Piper TTS setup |
| `migrate-raphael-voice.yml` | multi-host | Export & deploy fine-tuned voice |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS nightly training |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain

---
*Curated by Raphael from Git + RAG on 2026-12-17 10:44 AM EST.*
