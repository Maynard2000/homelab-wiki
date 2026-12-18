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

- **`_kokoro`** — instantiated on first request via `Kokoro(MODEL_PATH, VOICES_PATH)`
- **`_dsp`** — loaded from `raphael_dsp.json` on first request

Key paths:

| File | Purpose |
|---|---|
| `kokoro-v1.0.onnx` | Quantized TTS model weights |
| `voices-v1.0.bin` | Voice embedding binary |
| `raphael_dsp.json` | Custom DSP post-processing config |

The `apply_raphael_dsp()` function takes raw NumPy audio arrays and the sample rate, applies the DSP chain defined in the JSON config, and returns encoded audio bytes.

### STT Endpoint

Configured via `config.py`:

```
STT_URL = http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions
TTS_URL = http://{ORIN_NANO_HOST}:8880/v1/audio/speech
```

Both resolve to `orin-nano.home` by default. The STT endpoint follows the OpenAI Whisper API contract, making it a drop-in replacement for cloud transcription services.

### Legacy Piper Pipeline

The original Piper deployment used two Ansible playbooks:

- **`deploy_raphael_tts_ubuntu.yml`** — targets `thinkpad-p53`; installs `onnxruntime-gpu` in a venv at `/opt/piper/venv`, downloads `en_US-amy-medium.onnx`, and deploys a `ThreadingHTTPServer`-based synthesis server using `CUDAExecutionProvider`.
- **`deploy_raphael_tts_alpine.yml`** — targets Alpine-based worker nodes; uses `apk` packages (`py3-onnxruntime`, `py3-numpy`, `espeak-ng`) for zero-compilation deployment.

Both playbooks also deploy a reference audio extractor script (`extract_ref.sh`) that pulls a YouTube clip via `yt-dlp`, normalizes it with `ffmpeg` (highpass 120 Hz, lowpass 8 kHz, loudnorm to −16 LUFS), and saves a 22050 Hz mono WAV for voice cloning reference.

### Voice Migration (Piper → Kokoro)

The `migrate-raphael-voice.yml` playbook handles the full lifecycle:

1. **Export** — finds the latest PyTorch Lightning `.ckpt` on `thinkpad-p53`, exports it to `raphael.onnx` via `piper.train.export_onnx`
2. **Deploy** — copies `raphael.onnx` + `.onnx.json` to `agx-orin:/opt/raphael-multimodal/tts/voices/`, restarts `raphael-tts`, and verifies health at `http://localhost:8880/health`
3. **Retire** — stops and disables legacy `raphael-tts` on `thinkpad-p53` and `worker-01`

### GPT-SoVITS Nightly Training

The `nightly-tts-train.yml` playbook configures autonomous voice optimization on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`
- Uses the venv at `/opt/gpt-sovits/venv` with CUDA library paths for `cudss`, `cusparselt`, and CUDA 12.6
- Grants `maynard` passwordless `systemctl` control over `gpt-sovits-backend` and `raphael-tts` only (scoped sudoers rule at `/etc/sudoers.d/raphael-tts-train`)
- Runs as a `oneshot` systemd service triggered by `raphael-tts-nightly-train.timer` at **03:00 AM daily**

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
| `gpt-sovits-backend` | `orin-nano` | service | manual/boot |

### Ansible Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper + GPU venv |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Legacy Piper (Alpine) |
| `migrate-raphael-voice.yml` | multi-host | Export → deploy → retire |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS nightly timer |
| `deploy-orin-kokoro.yml` | `orin-nano` | Kokoro-82M sidecar |

### Environment Variables (config.py)

```python
STT_URL = os.getenv("STT_URL", "http://orin-nano.home:8001/v1/audio/transcriptions")
TTS_URL = os.getenv("TTS_URL", "http://orin-nano.home:8880

---
*Curated by Raphael from Git + RAG on 2026-12-18 08:39 AM EST.*
