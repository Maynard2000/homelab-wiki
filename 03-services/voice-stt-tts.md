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

Model paths are templated via Ansible variables (`{{ kokoro_dir }}`) and resolve to `/opt/raphael-multimodal/tts/`.

### STT Endpoint

Configured in `config.py` as:

```
STT_URL = http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions
TTS_URL = http://{ORIN_NANO_HOST}:8880/v1/audio/speech
```

Both use the `orin-nano.home` hostname by default, overridable via `.env`.

### Legacy Piper TTS (Ubuntu & Alpine)

Two Ansible playbooks deploy Piper on different OS families:

| Playbook | Target | Key Deps |
|---|---|---|
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | `onnxruntime-gpu`, `espeak-ng` |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | `py3-onnxruntime`, `espeak-ng` |

Both download `en_US-amy-medium.onnx` + `.json` from HuggingFace (base64-encoded URLs to avoid clipboard stripping). The Ubuntu variant creates a Python venv at `/opt/piper/venv` with `onnxruntime-gpu` for CUDA inference. The Alpine variant uses system `apk` packages for zero-compilation deployment.

The Ubuntu server (`/opt/piper/server.py`) is a `ThreadingHTTPServer` that runs ONNX inference with `CUDAExecutionProvider` fallback to `CPUExecutionProvider`, using `espeak-ng --ipa=3` for phoneme ID mapping.

### Voice Fine-Tuning & Export

The `migrate-raphael-voice.yml` playbook handles the full voice migration pipeline:

1. **Find** the latest `.ckpt` checkpoint on `thinkpad-p53` (excluding the base model).
2. **Export** to `raphael.onnx` via `piper.train.export_onnx`.
3. **Fetch** artifacts to `ai-master` staging at `/tmp/raphael-voice/`.
4. **Deploy** to `agx-orin` at `/opt/raphael-multimodal/tts/voices/`.
5. **Restart** `raphael-tts` and verify health at `http://localhost:8880/health`.
6. **Retire** legacy services on `thinkpad-p53` and `worker-01`.

### Nightly GPT-SoVITS Training

The `nightly-tts-train.yml` playbook configures autonomous voice optimization on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`.
- Creates a sudoers rule at `/etc/sudoers.d/raphael-tts-train` allowing `maynard` passwordless control of `gpt-sovits-backend` and `raphael-tts` services only.
- Installs a `oneshot` systemd service (`raphael-tts-nightly-train.service`) with CUDA library paths for the GPT-SoVITS venv at `/opt/gpt-sovits/venv`.
- Activates a daily **03:00 AM** timer (`raphael-tts-nightly-train.timer`).

## Deployment & Wiring

### Ports

| Port | Service | Protocol |
|---|---|---|
| `8001` | Faster-Whisper STT | HTTP (OpenAI-compat) |
| `8880` | Kokoro / Piper TTS | HTTP |

### Systemd Units

| Unit | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `orin-nano`, `agx-orin` | long-running | Manual/boot |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | Timer (03:00) |
| `gpt-sovits-backend` | `orin-nano` | long-running | Manual/boot |

### Key Playbooks

| Playbook | Purpose |
|---|---|
| `deploy-orin-kokoro.yml` | Deploy Kokoro sidecar to Orin Nano |
| `deploy_raphael_tts_ubuntu.yml` | Piper TTS on Ubuntu nodes |
| `deploy_raphael_tts_alpine.yml` | Piper TTS on Alpine nodes |
| `migrate-raphael-voice.yml` | Export fine-tuned voice, deploy, retire legacy |
| `nightly-tts-train.yml` | GPT-SoVITS nightly training timer |
| `migrate-tier0-to-orin-nano.yml` | Consolidate services to Orin Nano |

### Directory Layout

| Path | Contents |
|---|---|
| `/opt/raphael-multimodal/tts/` | Kokoro model, voices, DSP config |
| `/opt/piper/` | Legacy Piper server + venv |
| `/opt/raphael-tts/` | TTS scripts, refs, output |
| `/opt/raphael-tts-d

---
*Curated by Raphael from Git + RAG on 2026-12-17 01:19 PM EST.*
