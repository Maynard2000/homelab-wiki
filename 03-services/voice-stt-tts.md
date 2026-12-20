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

- **`_kokoro`** — instantiated on first call via `Kokoro(MODEL_PATH, VOICES_PATH)`.
- **`_dsp`** — loaded from `raphael_dsp.json` on first call.
- **`apply_raphael_dsp(audio, sr)`** — post-processes raw NumPy audio arrays through the DSP config before encoding to bytes.

Model and voice paths are templated via Ansible variables (`{{ kokoro_dir }}`), resolved at deploy time by `deploy-orin-kokoro.yml`.

### STT Endpoint

`STT_URL` is defined in `config.py` as:

```
http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions
```

This follows the OpenAI Whisper API contract, making it a drop-in replacement for any client expecting that schema.

### TTS Endpoint

`TTS_URL` resolves to:

```
http://{ORIN_NANO_HOST}:8880/v1/audio/speech
```

Both URLs are overridable via `.env` on the lab-runner.

### Legacy Piper Deployment

Two Ansible playbooks handle the original Piper TTS:

| Playbook | Target | Method |
|---|---|---|
| `deploy_raphael_tts_ubuntu.yml` | `thinkpad-p53` | venv + `onnxruntime-gpu` |
| `deploy_raphael_tts_alpine.yml` | `worker-01` | `apk` native `py3-onnxruntime` |

Both download `en_US-amy-medium.onnx` + `.json` from HuggingFace (base64-encoded URLs to prevent clipboard stripping), create `/opt/raphael-tts/` with `models/`, `refs/`, `output/`, and `scripts/` subdirectories, and deploy a Python HTTP server using `ThreadingHTTPServer` with `CUDAExecutionProvider` fallback to CPU.

### Voice Fine-Tuning & Export

The `migrate-raphael-voice.yml` playbook orchestrates the full voice lifecycle:

1. **Find** the latest `.ckpt` checkpoint on `thinkpad-p53` (excluding the base model).
2. **Export** to `raphael.onnx` via `piper.train.export_onnx`.
3. **Fetch** artifacts to `ai-master` staging at `/tmp/raphael-voice/`.
4. **Deploy** to `agx-orin` at `/opt/raphael-multimodal/tts/voices/`.
5. **Restart** `raphael-tts` and verify health at `http://localhost:8880/health`.
6. **Retire** legacy services on `thinkpad-p53` and `worker-01`.

### Nightly GPT-SoVITS Training

The `nightly-tts-train.yml` playbook configures autonomous voice optimization on `orin-nano`:

- Deploys `autonomous_voice_optimizer.py` to `/opt/raphael-tts-dataset/train_sage/`.
- Creates a `Type=oneshot` systemd service (`raphael-tts-nightly-train.service`) running under user `maynard`.
- Sets `LD_LIBRARY_PATH` to include CUDA 12.6, cuDSS, and cuSPARSELT libraries from the GPT-SoVITS venv.
- Grants passwordless `systemctl` for `gpt-sovits-backend` and `raphael-tts` only via `/etc/sudoers.d/raphael-tts-train`.
- Activates a daily timer at **03:00 AM** (`raphael-tts-nightly-train.timer`).

## Deployment & Wiring

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8001` | Faster-Whisper STT | HTTP (OpenAI-compat) |
| `8880` | Kokoro TTS / Piper TTS | HTTP |

### Systemd Units

| Unit | Host | Type | Trigger |
|---|---|---|---|
| `raphael-tts` | `agx-orin` | service | manual/restart |
| `raphael-tts-nightly-train` | `orin-nano` | oneshot | timer 03:00 |
| `gpt-sovits-backend` | `orin-nano` | service | controlled by optimizer |

### Key Playbooks

| Playbook | Purpose |
|---|---|
| `deploy-orin-kokoro.yml` | Deploy Kokoro-82M sidecar to Orin Nano |
| `deploy_raphael_tts_ubuntu.yml` | Legacy Piper on Ubuntu (P53) |
| `deploy_raphael_tts_alpine.yml` | Legacy Piper on Alpine (worker-01) |
| `migrate-raphael-voice.yml` | Export fine-tuned voice, deploy, retire legacy |
| `nightly-tts-train.yml` | GPT-SoVITS nightly training on Orin Nano |

### Environment Variables (from `config.py`)

| Variable | Default |
|---|---|
| `STT_URL` | `http://orin-nano.home:8001/v1/audio/transcriptions` |
| `TTS_URL` | `http://orin-nano.home:8880/v1/audio/speech` |

Both are overridable via `.env` on the lab-runner host.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition

---
*Curated by Raphael from Git + RAG on 2026-12-20 12:18 AM EST.*
