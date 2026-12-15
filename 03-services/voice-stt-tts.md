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

- **`MODEL_PATH`** → `kokoro-v1.0.onnx` — the quantized Kokoro-82M model
- **`VOICES_PATH`** → `voices-v1.0.bin` — pre-built voice embeddings
- **`DSP_PATH`** → `raphael_dsp.json` — custom post-processing config (EQ, normalization, etc.)

The `get_engine()` and `get_dsp()` functions use a singleton pattern: the model and DSP config are loaded once on first request and cached in module-level globals (`_kokoro`, `_dsp`). The `apply_raphael_dsp()` function takes raw audio from Kokoro and applies the configured DSP chain before returning bytes.

The service is exposed at `TTS_URL` (`http://orin-nano:8880/v1/audio/speech`), following the OpenAI TTS API convention.

### STT — Faster-Whisper

Faster-Whisper runs on `orin-nano` at port `8001`, exposing an OpenAI-compatible `/v1/audio/transcriptions` endpoint. The URL is configured via the `STT_URL` environment variable in `config.py`, defaulting to `http://orin-nano.home:8001/v1/audio/transcriptions`.

### Legacy Piper TTS

The original Piper-based TTS used the `en_US-amy-medium` voice model. Deployment playbooks exist for both Ubuntu (`deploy_raphael_tts_ubuntu.yml`) and Alpine (`deploy_raphael_tts_alpine.yml`):

- **Ubuntu (ThinkPad P53):** Installs `onnxruntime-gpu` in a venv at `/opt/piper`, downloads the ONNX model, and runs a `ThreadingHTTPServer` with CUDA execution provider.
- **Alpine (worker-01):** Uses native `py3-onnxruntime` via `apk` (zero C++ compilation), with `espeak-ng` for phoneme generation.

Both deploy to `/opt/raphael-tts` with subdirectories for `models`, `refs`, `output`, and `scripts`.

### Voice Fine-Tuning & Migration

The `migrate-raphael-voice.yml` playbook handles the full voice migration pipeline:

1. **Export** — Finds the latest PyTorch Lightning checkpoint on `thinkpad-p53`, exports it to `raphael.onnx` via `piper.train.export_onnx`
2. **Deploy** — Copies the ONNX model + config to `agx-orin` at `/opt/raphael-multimodal/tts/voices/`, restarts `raphael-tts`, and verifies health at `http://localhost:8880/health`
3. **Retire** — Stops and disables legacy `raphael-tts` on `worker-01`

### GPT-SoVITS Nightly Training

The `nightly-tts-train.yml` playbook configures autonomous voice optimization on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`
- Sets up a systemd oneshot service (`raphael-tts-nightly-train.service`) with CUDA library paths pointing to the GPT-SoVITS venv at `/opt/gpt-sovits/venv`
- Configures a **03:00 AM daily timer** (`raphael-tts-nightly-train.timer`)
- Grants `maynard` passwordless `systemctl` access for `gpt-sovits-backend` and `raphael-tts` services only (via `/etc/sudoers.d/raphael-tts-train`)

## Deployment & Wiring

### Ports & Endpoints

| Service | Port | Endpoint | Host |
|---|---|---|---|
| Faster-Whisper STT | `8001` | `/v1/audio/transcriptions` | `orin-nano` |
| Kokoro TTS | `8880` | `/v1/audio/speech` | `orin-nano` |
| Legacy Piper TTS | `8880` | `/health` | `agx-orin` |

### Environment Variables (config.py)

| Variable | Default | Purpose |
|---|---|---|
| `STT_URL` | `http://orin-nano.home:8001/...` | Whisper STT endpoint |
| `TTS_URL` | `http://orin-nano.home:8880/...` | Kokoro TTS endpoint |

### Systemd Services

| Unit | Type | Host | Trigger |
|---|---|---|---|
| `raphael-tts` | service | `orin-nano` | manual/boot |
| `raphael-tts-nightly-train` | oneshot | `orin-nano` | 03:00 timer |
| `gpt-sovits-backend` | service | `orin-nano` | manual/boot |

### Key Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper TTS setup |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Alpine Piper TTS setup |
| `migrate-raphael-voice.yml` | `thinkpad-p53` → `agx-orin` | Voice export & deploy |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS nightly training |
|

---
*Curated by Raphael from Git + RAG on 2026-12-14 07:00 PM EST.*
