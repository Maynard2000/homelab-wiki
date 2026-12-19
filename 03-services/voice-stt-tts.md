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
- **`apply_raphael_dsp(audio, sr)`** — post-processes raw NumPy audio arrays through the DSP config before encoding to bytes.

Model paths are templated via Ansible (`{{ kokoro_dir }}`), resolving to `/opt/raphael-multimodal/tts` at runtime. The service exposes a `/health` endpoint for readiness checks.

### STT Endpoint

Configured in `config.py`:

```
STT_URL = os.getenv("STT_URL",
    f"http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions")
TTS_URL = os.getenv("TTS_URL",
    f"http://{ORIN_NANO_HOST}:8880/v1/audio/speech")
```

Both default to `orin-nano.home` and are overridable via `.env`.

### Legacy Piper TTS (Historical)

Two Ansible playbooks deployed Piper on different OS families:

- **`deploy_raphael_tts_ubuntu.yml`** — targets `thinkpad-p53`; installs `onnxruntime-gpu` in a venv at `/opt/piper`, downloads `en_US-amy-medium.onnx`, and deploys a `ThreadingHTTPServer`-based `server.py` that runs espeak-ng phonemization → ONNX inference → WAV output.
- **`deploy_raphael_tts_alpine.yml`** — targets `worker-01`; uses `apk` packages (`py3-onnxruntime`, `espeak-ng`) for a zero-compilation Alpine deployment at `/opt/raphael-tts`.

Both were retired by `migrate-raphael-voice.yml`, which stops and disables `raphael-tts` on `thinkpad-p53` and `worker-01`.

### Voice Migration Pipeline

`migrate-raphael-voice.yml` orchestrates a three-host workflow:

1. **thinkpad-p53** — finds the latest PyTorch Lightning `.ckpt`, exports it to `raphael.onnx` via `piper.train.export_onnx`, fetches artifacts to `ai-master`.
2. **agx-orin** — copies `raphael.onnx` + `.json` to `/opt/raphael-multimodal/tts/voices`, restarts `raphael-tts`, verifies `/health` returns 200.
3. **worker-01** — stops and disables legacy `raphael-tts`.

### Nightly GPT-SoVITS Training

`nightly-tts-train.yml` deploys an autonomous voice optimizer on `orin-nano`:

- **Script**: `autonomous_voice_optimizer.py` at `/opt/raphael-tts-dataset/train_sage/`.
- **Venv**: `/opt/gpt-sovits/venv` with CUDA 12.6 library paths set via `LD_LIBRARY_PATH`.
- **Sudoers**: `/etc/sudoers.d/raphael-tts-train` grants `maynard` passwordless `systemctl` control over `gpt-sovits-backend` and `raphael-tts` only.
- **Systemd**: `raphael-tts-nightly-train.service` (type `oneshot`) triggered by `raphael-tts-nightly-train.timer` at **03:00 AM daily**.

## Deployment & Wiring

### Ports

| Port | Service | Protocol |
|---|---|---|
| `8001` | Faster-Whisper STT | HTTP (OpenAI-compat) |
| `8880` | Kokoro TTS / legacy Piper | HTTP |

### Systemd Units

| Unit | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `orin-nano` | service | manual/boot |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | timer 03:00 |
| `gpt-sovits-backend` | `orin-nano` | service | manual/boot |

### Key Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-kokoro.yml` | `orin-nano` | Deploy Kokoro sidecar |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS nightly training |
| `migrate-raphael-voice.yml` | p53 → orin | Export & deploy fine-tuned voice |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper (retired) |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Legacy Piper (retired) |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio. |
| **ONNX** | Open Neural Network Exchange — an open format for representing trained ML models so they can run across different hardware and runtimes. |
| **DSP** | Digital Signal Processing — algorithmic manipulation of audio (e

---
*Curated by Raphael from Git + RAG on 2026-12-18 11:42 PM EST.*
