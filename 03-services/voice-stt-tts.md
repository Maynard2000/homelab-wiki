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

- **`MODEL_PATH`** — `kokoro-v1.0.onnx` (the quantized Kokoro model)
- **`VOICES_PATH`** — `voices-v1.0.bin` (voice embeddings)
- **`DSP_PATH`** — `raphael_dsp.json` (custom post-processing config)

The `get_engine()` and `get_dsp()` functions initialize on first call, keeping startup fast. The `apply_raphael_dsp()` function takes raw NumPy audio arrays and applies the DSP chain before returning bytes. The service is reachable at `TTS_URL` (`http://orin-nano:8880/v1/audio/speech`).

### STT Endpoint

Faster-Whisper runs on port `8001` on the Orin Nano, configured via `STT_URL` in `config.py`. It exposes an OpenAI-compatible `/v1/audio/transcriptions` endpoint, making it a drop-in replacement for any client expecting the OpenAI Whisper API.

### Legacy Piper TTS

The original Piper deployment used `en_US-amy-medium` as the base voice. The Ubuntu playbook (`deploy_raphael_tts_ubuntu.yml`) set up a full pipeline on the ThinkPad P53:

- **System deps**: `ffmpeg`, `yt-dlp`, `python3`, `espeak-ng`, `onnxruntime-gpu`
- **Model dir**: `/opt/piper/voices/` with `.onnx` and `.onnx.json` files
- **Server**: A `ThreadingHTTPServer` at `/opt/piper/server.py` using CUDAExecutionProvider for GPU-accelerated inference
- **Phoneme pipeline**: `espeak-ng` converts text to IPA phonemes, which are mapped to model IDs via the config's `phoneme_id_map`

An Alpine variant (`deploy_raphael_tts_alpine.yml`) deployed the same Piper stack to worker nodes using `apk` packages (`py3-onnxruntime`, `py3-numpy`, `espeak-ng`) for zero-compilation deployment.

### Voice Fine-Tuning & Export

The `migrate-raphael-voice.yml` playbook handles the full voice migration pipeline:

1. **Find** the latest PyTorch Lightning checkpoint (`.ckpt`) on `thinkpad-p53`
2. **Export** it to ONNX via `piper.train.export_onnx`
3. **Fetch** the exported `raphael.onnx` + `raphael.onnx.json` to staging
4. **Deploy** to `agx-orin` at `/opt/raphael-multimodal/tts/voices/`
5. **Restart** `raphael-tts` and verify health at `http://localhost:8880/health`
6. **Retire** legacy services on `thinkpad-p53` and `worker-01`

### Nightly GPT-SoVITS Training

The `nightly-tts-train.yml` playbook configures autonomous voice optimization on the Orin Nano:

- **Script**: `autonomous_voice_optimizer.py` deployed to `/opt/raphael-tts-dataset/train_sage/`
- **Virtualenv**: `/opt/gpt-sovits/venv` with CUDA library paths configured via `LD_LIBRARY_PATH`
- **Sudoers**: Passwordless `systemctl` access scoped to `gpt-sovits-backend` and `raphael-tts` only
- **Systemd**: `raphael-tts-nightly-train.service` (oneshot) with a daily timer at **03:00 AM**

## Deployment & Wiring

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8001` | Faster-Whisper STT | HTTP (OpenAI-compat) |
| `8880` | Kokoro TTS / Piper TTS | HTTP |

### Key Paths

| Path | Purpose |
|---|---|
| `/opt/raphael-multimodal/tts` | Kokoro sidecar root |
| `/opt/piper/voices/` | Piper ONNX models |
| `/opt/raphael-tts/` | TTS scripts & refs |
| `/opt/raphael-tts-dataset/train_sage/` | GPT-SoVITS training |
| `/opt/gpt-sovits/venv` | GPT-SoVITS Python env |

### Systemd Services

| Unit | Type | Host | Trigger |
|---|---|---|---|
| `raphael-tts` | service | `agx-orin` | manual/restart |
| `raphael-tts-nightly-train` | oneshot | `orin-nano` | 03:00 timer |
| `gpt-sovits-backend` | service | `orin-nano` | manual/restart |

### Ansible Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Full Piper TTS setup |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Alpine native Piper |
| `migrate-raphael-voice.yml` | multi-host | Export & deploy fine-tuned voice |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS nightly training |

### Config.py Integration

Both STT and TTS are wired into the central `config.py` as environment-backed URLs:

```python
STT_URL = os.getenv("STT_URL

---
*Curated by Raphael from Git + RAG on 2026-12-19 11:25 PM EST.*
