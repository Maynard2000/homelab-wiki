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

- **`MODEL_PATH`** → `kokoro-v1.0.onnx` — the quantized Kokoro-82M model.
- **`VOICES_PATH`** → `voices-v1.0.bin` — pre-built voice embeddings.
- **`DSP_PATH`** → `raphael_dsp.json` — custom post-processing (EQ, normalization, tone shaping) applied to raw audio output.

The `get_engine()` function instantiates `Kokoro(MODEL_PATH, VOICES_PATH)` on first call; `get_dsp()` loads the JSON config similarly. The `apply_raphael_dsp()` function takes raw NumPy audio arrays and the sample rate, applies the DSP chain, and returns encoded bytes. This lazy pattern keeps cold-start fast while ensuring the model is resident in GPU memory after the first synthesis request.

### STT Endpoint

Faster-Whisper runs on port `8001` and exposes the standard OpenAI `/v1/audio/transcriptions` interface. The URL is configured in `config.py`:

```python
STT_URL = os.getenv("STT_URL", f"http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions")
TTS_URL = os.getenv("TTS_URL", f"http://{ORIN_NANO_HOST}:8880/v1/audio/speech")
```

Both resolve to `orin-nano.home` by default, keeping the voice pipeline co-located on the same CUDA-capable device.

### Legacy Piper TTS (Historical)

The original Piper deployment used `en_US-amy-medium` as a base voice. Two Ansible playbooks handled deployment:

- **`deploy_raphael_tts_ubuntu.yml`** — targets Ubuntu nodes (e.g., ThinkPad P53). Installs `onnxruntime-gpu`, downloads the ONNX model, and deploys a `ThreadingHTTPServer`-based Python server at `/opt/piper/server.py` using CUDA execution provider with CPU fallback.
- **`deploy_raphael_tts_alpine.yml`** — targets Alpine-based workers (e.g., `worker-01`). Uses `apk` packages (`py3-onnxruntime`, `py3-numpy`, `espeak-ng`) for zero-compilation deployment.

Both playbooks also deploy a reference audio extraction script (`extract_ref.sh`) that pulls a specific YouTube segment via `yt-dlp`, applies highpass/lowpass filtering and loudness normalization via `ffmpeg`, and saves a clean reference clip for voice cloning.

### Voice Migration & Fine-Tuning

The `migrate-raphael-voice.yml` playbook orchestrates the full voice lifecycle:

1. **Export** — finds the latest PyTorch Lightning checkpoint on `thinkpad-p53`, exports it to `raphael.onnx` via `piper.train.export_onnx`.
2. **Deploy** — copies the ONNX model + config to `agx-orin` at `/opt/raphael-multimodal/tts/voices/`, restarts `raphael-tts`, and verifies health at `http://localhost:8880/health`.
3. **Retire** — stops and disables legacy `raphael-tts` services on `thinkpad-p53` and `worker-01`.

### GPT-SoVITS Nightly Training

The `nightly-tts-train.yml` playbook configures autonomous voice optimization on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`.
- Creates a systemd oneshot service (`raphael-tts-nightly-train.service`) with CUDA library paths pointing to the GPT-SoVITS venv.
- Grants `maynard` passwordless `systemctl` control for `gpt-sovits-backend` and `raphael-tts` services only (via `/etc/sudoers.d/raphael-tts-train`).
- Activates a daily timer at **03:00 AM** to run the optimizer unattended.

## Deployment & Wiring

### Ports & Endpoints

| Service | Port | Endpoint | Host |
|---|---|---|---|
| Faster-Whisper STT | `8001` | `/v1/audio/transcriptions` | `orin-nano` |
| Kokoro TTS | `8880` | `/v1/audio/speech` | `orin-nano` |
| Piper TTS (legacy) | `8880` | `/health` | `agx-orin` |

### Systemd Services

| Unit | Type | Host | Trigger |
|---|---|---|---|
| `raphael-tts` | long-running | `agx-orin` | manual/boot |
| `raphael-tts-nightly-train` | oneshot | `orin-nano` | 03:00 timer |
| `gpt-sovits-backend` | long-running | `orin-nano` | manual/boot |

### Key Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper + venv setup |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Legacy Piper (Alpine) |
| `migrate-raphael-voice.yml` | multi-host | Export → deploy → retire |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS nightly training |
| `deploy-orin-kok

---
*Curated by Raphael from Git + RAG on 2026-12-19 06:49 AM EST.*
