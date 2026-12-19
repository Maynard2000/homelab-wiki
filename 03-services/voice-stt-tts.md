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
- **`apply_raphael_dsp(audio, sr)`** — post-processes raw numpy audio arrays through the DSP config before encoding to bytes.

Model paths are templated via Ansible (`{{ kokoro_dir }}`), resolving to `/opt/raphael-multimodal/tts` at deploy time.

### STT Endpoint

Configured in `config.py` as:

```
STT_URL = http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions
TTS_URL = http://{ORIN_NANO_HOST}:8880/v1/audio/speech
```

Both resolve to `orin-nano.home` by default. The TTS endpoint exposes an OpenAI-compatible `/v1/audio/speech` route.

### Legacy Piper TTS (Historical)

The original Piper deployment used `deploy_raphael_tts_ubuntu.yml` (ThinkPad P53) and `deploy_raphael_tts_alpine.yml` (Alpine worker nodes). Key components:

- **Voice model**: `en_US-amy-medium.onnx` + `.onnx.json` config
- **Phonemizer**: `espeak-ng` for text-to-phoneme ID mapping
- **Inference**: `onnxruntime` with `CUDAExecutionProvider` fallback to `CPUExecutionProvider`
- **HTTP server**: Python `ThreadingHTTPServer` at `/opt/piper/server.py`

The fine-tuned "Raphael" voice was trained on the ThinkPad P53 using PyTorch Lightning, then exported via `migrate-raphael-voice.yml`:

1. Find latest `.ckpt` checkpoint on `thinkpad-p53`
2. Export to `raphael.onnx` via `piper.train.export_onnx`
3. Copy ONNX + config to `agx-orin:/opt/raphael-multimodal/tts/voices/`
4. Restart `raphael-tts` systemd service on `agx-orin`
5. Verify health at `http://localhost:8880/health`

### GPT-SoVITS Nightly Training

The `nightly-tts-train.yml` playbook configures autonomous voice optimization on `orin-nano`:

- **Script**: `autonomous_voice_optimizer.py` deployed to `/opt/raphael-tts-dataset/train_sage/`
- **Virtualenv**: `/opt/gpt-sovits/venv` with CUDA library paths for aarch64
- **Systemd**: `raphael-tts-nightly-train.service` (oneshot) + `.timer` (daily at 03:00)
- **Sudoers**: Passwordless `systemctl` control for `gpt-sovits-backend` and `raphael-tts` only

## Deployment & Wiring

### Ports & Endpoints

| Port | Service | Protocol |
|---|---|---|
| `8001` | Faster-Whisper STT | HTTP (OpenAI-compat) |
| `8880` | Kokoro TTS / Piper TTS | HTTP (OpenAI-compat) |

### Systemd Services

| Unit | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `agx-orin` | long-running | Manual/restart |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | Timer (03:00) |
| `gpt-sovits-backend` | `orin-nano` | long-running | Manual/restart |

### Ansible Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-kokoro.yml` | `orin-nano` | Deploy Kokoro-82M sidecar |
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | Legacy Piper + training env |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | Native Alpine ONNX TTS |
| `migrate-raphael-voice.yml` | multi-host | Export fine-tuned voice |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS nightly timer |
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` | Kokoro server deployment |

### Key File Paths

| Path | Host | Contents |
|---|---|---|
| `/opt/raphael-multimodal/tts/` | `orin-nano` | Kokoro model + DSP |
| `/opt/piper/voices/` | `agx-orin` | Legacy ONNX voices |
| `/opt/gpt-sovits/venv/` | `orin-nano` | GPT-SoVITS Python env |
| `/opt/raphael-tts-dataset/train_sage/` | `orin-nano` | Nightly training scripts |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **STT** | Speech-to-Text — converting audio recordings into written text via transcription models. |
| **TTS** | Text-to-Speech — synthesizing human-like audio from

---
*Curated by Raphael from Git + RAG on 2026-12-18 07:07 PM EST.*
