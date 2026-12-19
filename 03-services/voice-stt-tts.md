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
- **`DSP_PATH`** → `raphael_dsp.json` — custom post-processing config (EQ, compression, normalization)

The `get_engine()` and `get_dsp()` functions use a global-singleton pattern: on first call they load the model/config into memory; subsequent calls return the cached instance. The `apply_raphael_dsp()` function takes raw audio numpy arrays and the sample rate, applies the DSP chain, and returns encoded audio bytes.

### STT Endpoint

Configured via `config.py`:

```
STT_URL = http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions
TTS_URL = http://{ORIN_NANO_HOST}:8880/v1/audio/speech
```

Both resolve to `orin-nano.home` by default. The STT endpoint follows the OpenAI Whisper API shape, making it a drop-in replacement for any client expecting that interface.

### Legacy Piper Pipeline

The original Piper deployment used two Ansible playbooks:

- **`deploy_raphael_tts_ubuntu.yml`** — targets `thinkpad-p53`; installs `onnxruntime-gpu` in a venv at `/opt/piper`, downloads `en_US-amy-medium.onnx`, and deploys a `ThreadingHTTPServer`-based synthesis server using CUDA execution provider.
- **`deploy_raphael_tts_alpine.yml`** — targets `worker-01`; uses native Alpine packages (`py3-onnxruntime`, `espeak-ng`) for zero-compilation deployment.

Both playbooks also deploy a **reference audio extractor** (`extract_ref.sh`) that pulls a clip from YouTube via `yt-dlp`, normalizes it with `ffmpeg` (highpass 120 Hz, lowpass 8 kHz, loudnorm to −16 LUFS), and saves it as `raphael_ref_predator.wav` for voice cloning reference.

### Voice Fine-Tuning & Migration

The **`migrate-raphael-voice.yml`** playbook handles the full voice lifecycle:

1. Finds the latest PyTorch Lightning checkpoint on `thinkpad-p53`
2. Exports it to ONNX via `piper.train.export_onnx`
3. Fetches the artifacts to the control node
4. Deploys `raphael.onnx` + `raphael.onnx.json` to `agx-orin` at `/opt/raphael-multimodal/tts/voices/`
5. Restarts `raphael-tts` and verifies health at `http://localhost:8880/health`
6. Retires legacy services on `thinkpad-p53` and `worker-01`

### GPT-SoVITS Nightly Training

The **`nightly-tts-train.yml`** playbook configures autonomous voice optimization on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`
- Uses a venv at `/opt/gpt-sovits/venv` with CUDA libraries (`cudss`, `cusparselt`, CUDA 12.6)
- Creates a sudoers rule allowing `maynard` to start/stop/restart `gpt-sovits-backend` and `raphael-tts` without password
- Installs a **systemd oneshot service** (`raphael-tts-nightly-train.service`) triggered by a daily timer at **03:00 AM**

## Deployment & Wiring

### Ports & Endpoints

| Port | Service | Protocol |
|---|---|---|
| `8001` | Faster-Whisper STT | HTTP (OpenAI-compat) |
| `8880` | Kokoro TTS / Piper TTS | HTTP |

### Systemd Units

| Unit | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `orin-nano`, `agx-orin` | service | manual/boot |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | timer (03:00) |
| `gpt-sovits-backend` | `orin-nano` | service | manual |

### Key Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-kokoro.yml` | `orin-nano` | Deploy Kokoro-82M sidecar |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper + training |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Legacy Alpine Piper |
| `migrate-raphael-voice.yml` | multi-host | Export & deploy fine-tuned voice |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS nightly optimizer |

### Environment Variables (config.py)

```python
STT_URL = "http://orin-nano.home:8001/v1/audio/transcriptions"
TTS_URL = "http://orin-nano.home:8880/v1/audio/speech"
```

These are consumed by the Raphael agent core for all voice I/O. Override via `.env` if the service moves hosts.

## Learning Corner: Acronyms

---
*Curated by Raphael from Git + RAG on 2026-12-18 08:36 PM EST.*
