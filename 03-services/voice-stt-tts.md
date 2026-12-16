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

Model paths are templated via Ansible (`{{ kokoro_dir }}`), resolving to `/opt/raphael-multimodal/tts` on the Orin Nano. The service listens on port **8880** and exposes a `/health` endpoint for readiness checks.

### STT — Faster-Whisper

Configured via `config.py`:

```
STT_URL = http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions
TTS_URL = http://{ORIN_NANO_HOST}:8880/v1/audio/speech
```

Both URLs are overridable via `.env`. The STT endpoint follows the OpenAI Whisper API contract, making it a drop-in replacement for any client expecting OpenAI's transcription interface.

### Legacy Piper TTS

The original Piper deployment used `en_US-amy-medium` as the base voice. The `deploy_raphael_tts_ubuntu.yml` playbook set up a full pipeline on the ThinkPad P53:

- **Directory**: `/opt/piper` with a Python venv containing `onnxruntime-gpu` and `numpy`.
- **Server**: A `ThreadingHTTPServer` at `/opt/piper/server.py` that loads the ONNX model with `CUDAExecutionProvider`, falling back to CPU.
- **Phonemization**: Uses `espeak-ng --ipa=3` to convert text to phoneme IDs, then feeds them through the ONNX session.

The Alpine variant (`deploy_raphael_tts_alpine.yml`) deployed the same Piper stack to `worker-01` using `apk` packages (`py3-onnxruntime`, `py3-numpy`, `espeak-ng`) for zero-compilation deployment.

### Voice Migration & Fine-Tuning

The `migrate-raphael-voice.yml` playbook orchestrates a three-host pipeline:

1. **thinkpad-p53** — Finds the latest PyTorch Lightning checkpoint (`.ckpt`), exports it to `raphael.onnx` via `piper.train.export_onnx`, and fetches the artifacts to the Ansible control node.
2. **agx-orin** — Receives `raphael.onnx` + `raphael.onnx.json` into `/opt/raphael-multimodal/tts/voices`, restarts `raphael-tts`, and verifies health at `http://localhost:8880/health`.
3. **worker-01** — Stops and disables the legacy `raphael-tts` service (cleanup).

### GPT-SoVITS Nightly Training

The `nightly-tts-train.yml` playbook configures autonomous voice optimization on the Orin Nano:

- **Script**: `autonomous_voice_optimizer.py` deployed to `/opt/raphael-tts-dataset/train_sage/`.
- **Virtualenv**: `/opt/gpt-sovits/venv` with CUDA library paths set via `LD_LIBRARY_PATH`.
- **Sudoers**: A scoped `/etc/sudoers.d/raphael-tts-train` grants `maynard` passwordless control over `gpt-sovits-backend` and `raphael-tts` services only.

## Deployment & Wiring

### Ports & Endpoints

| Port | Service | Endpoint |
|---|---|---|
| `8001` | Faster-Whisper STT | `/v1/audio/transcriptions` |
| `8880` | Kokoro TTS | `/v1/audio/speech`, `/health` |

### Systemd Services

| Unit | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `orin-nano` | long-running | Boot / manual |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | Timer (03:00 daily) |
| `raphael-tts-nightly-train.timer` | `orin-nano` | timer | Persistent, enabled |

The nightly training service runs as user `maynard` with `Type=oneshot`, activated by a systemd timer at **03:00 AM** daily. The timer is enabled and started by the playbook.

### Key Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper TTS + training env |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Alpine-native Piper TTS |
| `migrate-raphael-voice.yml` | Multi-host | Export fine-tuned ONNX, deploy |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS nightly optimizer |
| `deploy-orin-kokoro.yml` | `orin-nano` | Kokoro-82M sidecar deployment |

### Reference Audio Extraction

The Alpine playbook includes a reference audio extractor (`extract_ref.sh`) that uses `yt-dlp` to pull a specific YouTube clip segment (`09:52–10:11`), then applies `ffmpeg` filtering (highpass 120 Hz, lowpass

---
*Curated by Raphael from Git + RAG on 2026-12-16 02:31 AM EST.*
