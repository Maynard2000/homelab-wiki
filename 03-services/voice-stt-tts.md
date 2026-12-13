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

The Kokoro server lives at `/opt/raphael-multimodal/tts/` on the Orin Nano. Key files:

| Path | Purpose |
|---|---|
| `kokoro-v1.0.onnx` | Quantized Kokoro-82M model |
| `voices-v1.0.bin` | Voice embedding weights |
| `raphael_dsp.json` | Custom DSP post-processing config |
| `raphael.onnx` | Fine-tuned Raphael voice (migrated) |
| `raphael.onnx.json` | Raphael voice config |

The FastAPI app exposes `POST /v1/audio/speech` (matching `TTS_URL` in `config.py`) and a `/health` endpoint used by deployment playbooks for verification.

### Piper TTS (Legacy / Worker Nodes)

Two Ansible playbooks deploy Piper on worker nodes:

- **`deploy_raphael_tts_ubuntu.yml`** — targets `thinkpad-p53`. Installs `onnxruntime-gpu` in a Python venv at `/opt/piper/venv`, downloads the `en_US-amy-medium` voice model, and deploys a `ThreadingHTTPServer`-based TTS server (`server.py`) that uses `espeak-ng` for phoneme ID mapping and CUDA-accelerated ONNX inference.

- **`deploy_raphael_tts_alpine.yml`** — targets `worker-01` (Alpine Linux). Uses native `apk` packages (`py3-onnxruntime`, `py3-numpy`, `espeak-ng`) for zero-compilation deployment. Includes a reference audio extraction script (`extract_ref.sh`) that pulls a specific YouTube clip via `yt-dlp`, normalizes it with `ffmpeg` (highpass/lowpass filtering, loudness normalization to -16 LUFS), and saves it as a voice reference.

Both playbooks create the directory structure under `/opt/raphael-tts/` with subdirectories for `models`, `refs`, `output`, and `scripts`.

### Voice Training Pipeline

The **`migrate-raphael-voice.yml`** playbook handles the full voice migration:

1. Finds the latest Lightning checkpoint on `thinkpad-p53`
2. Exports it to `raphael.onnx` via `piper.train.export_onnx`
3. Fetches the ONNX files to `ai-master` staging (`/tmp/raphael-voice/`)
4. Copies them to `agx-orin` at `/opt/raphael-multimodal/tts/voices/`
5. Restarts `raphael-tts` and verifies health at `localhost:8880/health`
6. Retires legacy services on `thinkpad-p53` and `worker-01`

The **`nightly-tts-train.yml`** playbook configures autonomous voice optimization on the Orin Nano:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`
- Uses the GPT-SoVITS venv at `/opt/gpt-sovits/venv`
- Sets extensive `LD_LIBRARY_PATH` for CUDA 12.6 libraries on aarch64
- Configures a systemd oneshot service (`raphael-tts-nightly-train`) triggered by a daily timer at **03:00 AM**
- Grants `maynard` passwordless sudo for `gpt-sovits-backend` and `raphael-tts` service control only

### Config.py Integration

The central `config.py` wires everything together:

```python
STT_URL = f"http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions"
TTS_URL = f"http://{ORIN_NANO_HOST}:8880/v1/audio/speech"
```

Both are overridable via `.env` environment variables.

## Deployment & Wiring

### Ports

| Port | Service | Protocol |
|---|---|---|
| `8001` | Faster-Whisper STT | HTTP (OpenAI-compat) |
| `8880` | Kokoro / Piper TTS | HTTP (OpenAI-compat) |

### Systemd Services

| Service | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `agx-orin` / `orin-nano` | long-running | Manual / boot |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | Timer (03:00 daily) |
| `gpt-sovits-backend` | `orin-nano` | long-running | Manual / boot |

### Ansible Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Piper TTS with GPU |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Piper TTS native Alpine |
| `migrate-raphael-voice.yml` | `thinkpad-p53` → `agx-orin` | Voice model migration |
| `nightly-tts-train.yml` | `orin-nano` | Autonomous GPT-SoVITS training |
| `deploy-orin-kokoro.yml` | `orin-nano` | Kokoro-82M deployment |

### Key Dependencies

- **CUDA 12.6** (aarch64) for GPU inference on Orin Nano
- **espeak-ng** for phoneme generation (Piper pipeline)
- **ffmpeg** for audio

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 07:11 PM EST.*
