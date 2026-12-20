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

- **Model path:** `kokoro-v1.0.onnx` — the quantized Kokoro-82M ONNX model.
- **Voices path:** `voices-v1.0.bin` — binary voice embeddings for selectable speaker profiles.
- **DSP config:** `raphael_dsp.json` — custom post-processing parameters (EQ, normalization, etc.) applied to raw audio before output.

The `get_engine()` function instantiates `Kokoro(MODEL_PATH, VOICES_PATH)` on first call. The `get_dsp()` function loads the JSON DSP config. The `apply_raphael_dsp(audio, sr)` function applies the DSP chain to the raw numpy audio array and returns encoded bytes. This lazy pattern keeps cold-start fast and avoids holding GPU memory until the first synthesis request.

The TTS endpoint is exposed at `TTS_URL` (`http://orin-nano:8880/v1/audio/speech`), following the OpenAI-compatible speech API convention.

### Legacy Piper TTS

The original Piper deployment used `en_US-amy-medium` as the base voice. A custom "Raphael" voice was fine-tuned using PyTorch Lightning on the ThinkPad P53 (`thinkpad-p53`), then exported to ONNX via `migrate-raphael-voice.yml`. The playbook:

1. Finds the latest `.ckpt` checkpoint on the P53.
2. Exports it to `raphael.onnx` + `raphael.onnx.json`.
3. Fetches artifacts to `ai-master` staging.
4. Copies them to `agx-orin` at `/opt/raphael-multimodal/tts/voices/`.
5. Restarts `raphael-tts` on `agx-orin` and verifies health at `http://localhost:8880/health`.
6. Stops and disables legacy `raphael-tts` on `worker-01`.

The Piper server itself (`/opt/piper/server.py`) uses `onnxruntime` with `CUDAExecutionProvider` and `espeak-ng` for phoneme-to-ID conversion. It runs as a `ThreadingHTTPServer` on port `8880`.

### GPT-SoVITS Nightly Training

The `nightly-tts-train.yml` playbook deploys an autonomous voice optimizer on `orin-nano`:

- **Script:** `/opt/raphael-tts-dataset/train_sage/autonomous_voice_optimizer.py`
- **Virtualenv:** `/opt/gpt-sovits/venv`
- **Systemd service:** `raphael-tts-nightly-train.service` (type `oneshot`)
- **Timer:** `raphael-tts-nightly-train.timer` — fires daily at **03:00 AM**
- **Sudoers:** `maynard` gets passwordless `systemctl` control for `gpt-sovits-backend` and `raphael-tts` only.

The `LD_LIBRARY_PATH` is set to include CUDA 12.6 libraries for aarch64, ensuring GPU-accelerated training on the Orin Nano's ARM architecture.

## Deployment & Wiring

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8001` | Faster-Whisper STT | HTTP (OpenAI-compat) |
| `8880` | Kokoro TTS / Piper TTS | HTTP (OpenAI-compat) |

### Key Environment Variables (from `config.py`)

| Variable | Default Value |
|---|---|
| `STT_URL` | `http://orin-nano.home:8001/v1/audio/transcriptions` |
| `TTS_URL` | `http://orin-nano.home:8880/v1/audio/speech` |

### Systemd Units

| Unit | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `agx-orin` | service | manual/restart |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | timer (03:00) |
| `raphael-tts-nightly-train.timer` | `orin-nano` | timer | daily |

### Ansible Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Piper TTS server + venv |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Native Alpine ONNX TTS |
| `migrate-raphael-voice.yml` | P53 → `agx-orin` | Export & deploy fine-tuned voice |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS nightly training |
| `deploy-orin-kokoro.yml` | `orin-nano` | Kokoro-82M sidecar |

### Directory Layout

| Path | Host | Contents |
|---|---|---|
| `/opt/raphael-multimodal/tts` | `orin-nano` | Kokoro sidecar + models |
| `/opt/piper/voices` | `thinkpad-p53` | Piper ONNX models |
| `/opt/raphael-tts` | `worker-01` | Alpine TTS scripts |
| `/opt/raphael-tts-dataset/train_sage` | `orin-nano` | GPT-So

---
*Curated by Raphael from Git + RAG on 2026-12-20 03:36 AM EST.*
