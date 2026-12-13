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
| `kokoro-v1.0.onnx` | Quantized Kokoro-82M model weights |
| `voices-v1.0.bin` | Pre-built voice embeddings |
| `raphael_dsp.json` | Custom DSP post-processing config |

The FastAPI app uses two lazy-loading singletons (`_kokoro`, `_dsp`) so the server starts instantly and only pays the model-load cost on the first `/v1/audio/speech` request. The `apply_raphael_dsp()` function reads the DSP config and post-processes the raw numpy audio array before encoding it to bytes for the HTTP response.

### Faster-Whisper STT

Referenced in `config.py` as:

```
STT_URL = http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions
```

This exposes an OpenAI-compatible `/v1/audio/transcriptions` endpoint, meaning any client that speaks the OpenAI Whisper API can point at it without modification.

### Legacy Piper TTS (Historical)

Two Ansible playbooks deployed Piper to different OS families:

- **`deploy_raphael_tts_ubuntu.yml`** — targets `thinkpad-p53`; installs `onnxruntime-gpu` in a venv at `/opt/piper/venv`, downloads `en_US-amy-medium.onnx` + `.json` to `/opt/piper/voices/`, and deploys a `server.py` that runs an ONNX `InferenceSession` with `CUDAExecutionProvider`. Phonemization uses `espeak-ng --ipa=3`.
- **`deploy_raphael_tts_alpine.yml`** — targets `worker-01`; uses `apk` packages (`py3-onnxruntime`, `py3-numpy`, `espeak-ng`) for a zero-compilation native Alpine install at `/opt/raphael-tts/`.

Both playbooks also deploy a reference-audio extraction script (`extract_ref.sh`) that pulls a YouTube clip via `yt-dlp`, then normalizes it with `ffmpeg` (highpass 120 Hz, lowpass 8 kHz, loudnorm to −16 LUFS) to produce a clean training reference at `raphael_ref_predator.wav`.

### Voice Migration Playbook

`migrate-raphael-voice.yml` orchestrates a three-host pipeline:

1. **thinkpad-p53** — finds the latest PyTorch Lightning `.ckpt`, exports it to `raphael.onnx` via `piper.train.export_onnx`, and fetches the artifacts to `ai-master` staging.
2. **agx-orin** — copies `raphael.onnx` + `.json` into `/opt/raphael-multimodal/tts/voices/`, restarts `raphael-tts`, and verifies health at `http://localhost:8880/health`.
3. **worker-01** — stops and disables the legacy `raphael-tts` service.

### GPT-SoVITS Nightly Training

`nightly-tts-train.yml` deploys an autonomous voice optimizer to `orin-nano`:

- **Script**: `autonomous_voice_optimizer.py` at `/opt/raphael-tts-dataset/train_sage/`
- **Venv**: `/opt/gpt-sovits/venv`
- **Systemd service**: `raphael-tts-nightly-train.service` (type `oneshot`, user `maynard`)
- **Timer**: `raphael-tts-nightly-train.timer` fires daily at **03:00 AM**
- **Sudoers**: `/etc/sudoers.d/raphael-tts-train` grants `maynard` passwordless `systemctl` control over `gpt-sovits-backend` and `raphael-tts` only

The service sets `LD_LIBRARY_PATH` to include CUDA 12.6 libraries for aarch64, cuDSS, and cuSPARSELt.

## Deployment & Wiring

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8001` | Faster-Whisper STT | HTTP (OpenAI-compat) |
| `8880` | Kokoro TTS / legacy Piper | HTTP |

### Systemd Units

| Unit | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `orin-nano`, `agx-orin` | service | on-demand |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | 03:00 timer |
| `gpt-sovits-backend` | `orin-nano` | service | on-demand |

### Ansible Playbooks

| Playbook | Target | Role |
|---|---|---|
| `deploy-orin-kokoro.yml` | `orin-nano` | Deploy Kokoro sidecar |
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` | Migrate Kokoro from legacy |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper (Ubuntu) |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Legacy Piper (Alpine) |
| `migrate-raphael-voice.yml` | multi-host | Export & deploy fine-tuned voice |
| `nightly-tts-train.yml` | `orin-nano` | G

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 12:38 AM EST.*
