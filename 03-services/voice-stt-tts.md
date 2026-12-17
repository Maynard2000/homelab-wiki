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

- **`MODEL_PATH`** — `/opt/raphael-multimodal/tts/kokoro-v1.0.onnx`
- **`VOICES_PATH`** — `/opt/raphael-multimodal/tts/voices-v1.0.bin`
- **`DSP_PATH`** — `/opt/raphael-multimodal/tts/raphael_dsp.json`

On first request, `get_engine()` instantiates a `Kokoro` object from the model and voices files. `get_dsp()` loads the JSON DSP config. The `apply_raphael_dsp()` function post-processes raw audio arrays (applying gain, EQ, or other shaping) before encoding to bytes. The endpoint is exposed at `TTS_URL` (`http://orin-nano:8880/v1/audio/speech`), matching the OpenAI TTS API shape.

### STT Endpoint

`STT_URL` is configured in `config.py` as `http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions`. The service accepts audio uploads and returns transcription text, compatible with the OpenAI Whisper API contract.

### Legacy Piper TTS (Superseded)

The original Piper deployment used `en_US-amy-medium` as a base voice. The `deploy_raphael_tts_ubuntu.yml` playbook set up a full pipeline on the ThinkPad P53:

1. Installed `onnxruntime-gpu`, `espeak-ng`, and `ffmpeg` in a Python venv at `/opt/piper`.
2. Downloaded the ONNX model and JSON config to `/opt/piper/voices/`.
3. Deployed a `server.py` HTTP server using `ThreadingHTTPServer` with CUDA execution provider fallback to CPU.
4. Phonemization was handled by piping text through `espeak-ng --ipa=3` to generate phoneme IDs, which were fed into the ONNX inference session.

The `deploy_raphael_tts_alpine.yml` playbook deployed a similar native Alpine variant on worker nodes using `apk` packages (`py3-onnxruntime`, `py3-numpy`, `espeak-ng`) with zero C++ compilation.

### Voice Fine-Tuning & Migration

The `migrate-raphael-voice.yml` playbook orchestrates the full voice lifecycle:

1. **Export** — Finds the latest PyTorch Lightning `.ckpt` on `thinkpad-p53`, exports it to `raphael.onnx` via `piper.train.export_onnx`, and copies the config alongside.
2. **Deploy** — Fetches the ONNX files to `ai-master` staging, then copies them to `agx-orin` at `/opt/raphael-multimodal/tts/voices/`.
3. **Restart & Verify** — Restarts `raphael-tts` on `agx-orin`, polls `/health` until HTTP 200.
4. **Retire** — Stops and disables legacy `raphael-tts` on `thinkpad-p53` and `worker-01`.

### Nightly GPT-SoVITS Training

The `nightly-tts-train.yml` playbook configures autonomous voice optimization on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`.
- Creates a systemd oneshot service (`raphael-tts-nightly-train.service`) running under user `maynard` with CUDA library paths pointing to the GPT-SoVITS venv at `/opt/gpt-sovits/venv`.
- Grants passwordless `systemctl` control for `gpt-sovits-backend` and `raphael-tts` services via `/etc/sudoers.d/raphael-tts-train`.
- Activates a daily timer at **03:00 AM** to trigger the training cycle.

## Deployment & Wiring

### Ports & Endpoints

| Service | Port | Endpoint Path |
|---|---|---|
| Faster-Whisper STT | `8001` | `/v1/audio/transcriptions` |
| Kokoro TTS | `8880` | `/v1/audio/speech` |
| Kokoro Health | `8880` | `/health` |

### Systemd Services

| Unit | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `orin-nano` | long-running | manual/boot |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | 03:00 timer |
| `gpt-sovits-backend` | `orin-nano` | long-running | manual/boot |

### Key Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-kokoro.yml` | `orin-nano` | Deploy Kokoro sidecar |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper + training |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Legacy Alpine Piper |
| `migrate-raphael-voice.yml` | multi-host | Export & deploy fine-tuned voice |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS nightly training |

### Environment Variables (config.py)

- **`STT_URL`** — defaults to `http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions`
- **`TTS_URL`

---
*Curated by Raphael from Git + RAG on 2026-12-17 04:24 PM EST.*
