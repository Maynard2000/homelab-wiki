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

The FastAPI app uses two lazy-loaded globals (`_kokoro`, `_dsp`). On first request, `get_engine()` instantiates `Kokoro(MODEL_PATH, VOICES_PATH)` and `get_dsp()` reads the JSON config. The function `apply_raphael_dsp(audio, sr)` applies custom signal-processing (EQ, normalization, etc.) before returning raw audio bytes. The service listens on port **8880** and exposes `/v1/audio/speech` (OpenAI-compatible) and `/health`.

### Faster-Whisper STT

Faster-Whisper runs on `orin-nano:8001` and exposes an OpenAI-compatible `/v1/audio/transcriptions` endpoint. The URL is configured in `config.py` via:

```python
STT_URL = os.getenv("STT_URL", f"http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions")
```

Raphael's core code calls this endpoint to transcribe voice input into text for downstream processing.

### Legacy Piper TTS

The original Piper deployment used `en_US-amy-medium` as the base voice. Two Ansible playbooks handled deployment:

- **`deploy_raphael_tts_ubuntu.yml`** — targets Ubuntu nodes (e.g., `thinkpad-p53`). Installs `onnxruntime-gpu` in a venv at `/opt/piper/venv`, downloads the ONNX model and config, and deploys a `server.py` that runs an `ort.InferenceSession` with `CUDAExecutionProvider`. Text is phonemized via `espeak-ng --ipa=3` before inference.

- **`deploy_raphael_tts_alpine.yml`** — targets Alpine-based worker nodes (`worker-01`). Uses `apk` packages (`py3-onnxruntime`, `py3-numpy`, `espeak-ng`) for zero-compilation deployment.

### Fine-Tuned Voice Export & Migration

The **`migrate-raphael-voice.yml`** playbook handles the full voice migration pipeline:

1. **Export** — On `thinkpad-p53`, finds the latest PyTorch Lightning checkpoint (`.ckpt`), runs `piper.train.export_onnx` to produce `raphael.onnx`, and copies the matching `raphael.onnx.json` config.
2. **Deploy** — Fetches the exported files to `ai-master` staging, then copies them to `agx-orin` at `/opt/raphael-multimodal/tts/voices/`.
3. **Restart & verify** — Restarts `raphael-tts` on `agx-orin`, then polls `http://localhost:8880/health` until HTTP 200.
4. **Retire** — Stops and disables legacy `raphael-tts` on `worker-01`.

### GPT-SoVITS Nightly Training

The **`nightly-tts-train.yml`** playbook configures autonomous voice optimization on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`.
- Creates a systemd oneshot service (`raphael-tts-nightly-train.service`) running under user `maynard` with CUDA library paths pointing to the GPT-SoVITS venv at `/opt/gpt-sovits/venv`.
- A companion timer fires daily at **03:00 AM**.
- Grants `maynard` passwordless `systemctl` access for `gpt-sovits-backend` and `raphael-tts` start/stop/restart only, via `/etc/sudoers.d/raphael-tts-train`.

## Deployment & Wiring

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8001` | Faster-Whisper STT | HTTP (OpenAI-compat) |
| `8880` | Kokoro TTS / Piper TTS | HTTP (OpenAI-compat) |

### Systemd Services

| Unit | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `orin-nano`, `agx-orin` | long-running | Manual / boot |
| `raphael-tts-nightly-train.service` | `orin-nano` | oneshot | Timer (03:00 daily) |
| `raphael-tts-nightly-train.timer` | `orin-nano` | timer | Enabled & started |
| `gpt-sovits-backend` | `orin-nano` | long-running | Controlled by optimizer |

### Ansible Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper TTS on Ubuntu |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Legacy Piper TTS on Alpine |
| `migrate-raphael-voice.yml` | `thinkpad-p53`, `agx-orin`, `worker-01` | Export & deploy fine-tuned voice |
| `nightly-tts-train.yml` | `orin-nano

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 05:52 AM EST.*
