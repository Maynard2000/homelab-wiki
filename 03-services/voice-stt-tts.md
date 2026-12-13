# Service Deep-Dive: Speech-to-Text (STT) & Text-to-Speech (TTS)

## Purpose & Architecture

The homelab's voice pipeline gives Raphael the ability to **listen** (STT) and **speak** (TTS). Both capabilities run on the Orin Nano (`orin-nano` / `192.168.1.116`), which has the CUDA-accelerated ARM GPU needed for real-time inference. The architecture spans three TTS engines that have evolved over time, plus a single STT service:

| Service | Engine | Port | Host |
|---|---|---|---|
| STT | Faster-Whisper | `8001` | `orin-nano` (`192.168.1.116`) |
| TTS (primary) | Kokoro-82M ONNX | `8880` | `orin-nano` (`192.168.1.116`) |
| TTS (legacy) | Piper ONNX | `8880` | `agx-orin` |
| TTS (training) | GPT-SoVITS | — | `orin-nano` (`192.168.1.116`) |

The **Kokoro-82M** sidecar is the current production TTS engine. It's a FastAPI app that loads a quantized ONNX model (`kokoro-v1.0.onnx`) with a voices binary (`voices-v1.0.bin`) and applies custom DSP post-processing via `raphael_dsp.json` before returning audio bytes. The engine and DSP config are lazily loaded on first request to minimize startup time.

**Faster-Whisper** handles STT at `STT_URL` (`http://orin-nano:8001/v1/audio/transcriptions`), exposing an OpenAI-compatible transcription endpoint.

The **voice evolution** tells the story: the lab started with **Piper** (a lightweight ONNX TTS using `en_US-amy-medium`), fine-tuned a custom "Raphael" voice via PyTorch Lightning on the ThinkPad P53, exported it to ONNX, and deployed it to the AGX Orin. That legacy service has since been superseded by Kokoro-82M on the Orin Nano, with **GPT-SoVITS** running nightly autonomous training to further refine voice quality.

## Configuration & Components

### Kokoro TTS Sidecar (Primary)

The Kokoro server lives at `/opt/raphael-multimodal/tts/` on `orin-nano`. Key files:

| File | Purpose |
|---|---|
| `kokoro-v1.0.onnx` | Quantized Kokoro-82M model |
| `voices-v1.0.bin` | Voice embeddings binary |
| `raphael_dsp.json` | Custom DSP post-processing config |

The FastAPI app uses two lazy-loaded globals (`_kokoro`, `_dsp`). On first request, `get_engine()` instantiates `Kokoro(MODEL_PATH, VOICES_PATH)` and `get_dsp()` reads the JSON config. The `apply_raphael_dsp()` function takes raw numpy audio and sample rate, applies the DSP chain, and returns encoded bytes. The service listens on port **8880** and exposes `/v1/audio/speech` (OpenAI-compatible) plus a `/health` endpoint.

### Faster-Whisper STT

Referenced in `config.py` as:

```
STT_URL = http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions
```

This is an OpenAI-compatible transcription endpoint. Raphael's runner calls it with audio bytes and receives text back. The service runs on `orin-nano` port **8001**.

### Legacy Piper TTS

Two Ansible playbooks deployed Piper on different platforms:

- **`deploy_raphael_tts_ubuntu.yml`** — targets `thinkpad-p53`. Installs `onnxruntime-gpu` in a venv at `/opt/piper/venv`, downloads `en_US-amy-medium.onnx` + `.json` to `/opt/piper/voices/`, and deploys a `server.py` that uses `CUDAExecutionProvider` for GPU-accelerated inference. Phonemization is handled by `espeak-ng`.

- **`deploy_raphael_tts_alpine.yml`** — targets `worker-01` (Alpine Linux). Uses native `apk` packages (`py3-onnxruntime`, `py3-numpy`, `espeak-ng`) for zero-compilation deployment. Also includes a reference audio extraction script (`extract_ref.sh`) that pulls a clip from YouTube via `yt-dlp` and normalizes it with `ffmpeg` (highpass/lowpass/loudnorm) for use as a voice reference.

### Fine-Tuned Voice Export & Migration

The `migrate-raphael-voice.yml` playbook handles the full lifecycle:

1. **Export** — finds the latest `.ckpt` checkpoint on `thinkpad-p53`, runs `piper.train.export_onnx` to produce `raphael.onnx`, and copies the config alongside it.
2. **Deploy** — copies `raphael.onnx` + `raphael.onnx.json` to `/opt/raphael-multimodal/tts/voices/` on `agx-orin`, restarts `raphael-tts`, and verifies health at `http://localhost:8880/health`.
3. **Retire** — stops and disables legacy `raphael-tts` on `thinkpad-p53` and `worker-01`.

### GPT-SoVITS Nightly Training

The `nightly-tts-train.yml` playbook configures autonomous voice optimization on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`.
- Creates a systemd oneshot service (`raphael-tts-nightly-train.service`) running under user `maynard` with CUDA library paths pointing to the GPT-SoVITS venv at `/opt/gpt-sovits/venv`.
- A companion timer fires daily at **03:00 AM**.
- Grants `maynard` passwordless `systemctl` access for `gpt-sovits-backend` and `raphael-tts` services only (scoped via `/etc/sudoers.d/raphael-tts-train`).

## Deployment & Wiring

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8001` | Faster-Whisper STT | HTTP (OpenAI-compat) |
| `8880` | Kokoro TTS / Piper TTS | HTTP (OpenAI-compat) |

### Systemd Services

| Unit | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `orin-nano`, `agx-orin` | long-running | Manual/dep |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | Timer 03:00 |
| `gpt-sovits-backend` | `orin-nano` | long-running | Manual |

### Ansible Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Piper TTS + GPU venv |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Native Alpine Piper |
| `migrate-raphael-voice.yml` | p53 → agx-orin | Export & deploy fine-tuned ONNX |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS nightly training |

### Environment Variables (config.py)

```python
STT_URL = "http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions"
TTS_URL = "http://{ORIN_NANO_HOST}:8880

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 05:12 AM EST.*
