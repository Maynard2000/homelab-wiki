# Voice Optimization Playbooks

## Overview

The Voice Optimization Playbooks are Ansible-driven automation tools that deploy and manage a local text-to-speech (TTS) pipeline in the homelab. The core workload runs a **Kokoro-82M** speech-synthesis engine behind a lightweight FastAPI service, deployed primarily to the Jetson AGX Orin node. A supporting playbook handles training workflows and audio post-processing via `ffmpeg`.

---

## Installed & Configured Components

| Component | Role |
|-----------|------|
| **Ansible** | Automation engine; orchestrates all deploys |
| **Kokoro-82M** | TTS model (82M params) for speech synthesis |
| **FastAPI** | Python web framework exposing the TTS API |
| **NumPy** | DSP processing (peak normalization, stereo mixing) |
| **ffmpeg** | Audio encoding/conversion in training pipelines |

> **Pruned from prior wiki:** Nginx, Prometheus, Grafana, Kubernetes, RabbitMQ, Redis, PostgreSQL, Fluentd, Elasticsearch, and Kibana do **not** appear in any canonical playbook or RAG snippet for this subsystem. They have been removed as stale references.

---

## What Each Component Does (Plain English)

- **Kokoro-82M** — A compact neural TTS model that converts text input into stereo WAV audio. It runs locally on the Orin's GPU, avoiding cloud dependencies.
- **FastAPI service** — Wraps the model in two endpoints:
  - `GET /health` — returns engine status, active voice, and DSP config.
  - `POST /v1/audio/speech` — accepts a JSON body with `input` (text), `voice` (default `af_aoede`), and `response_format` (default `wav`), then returns synthesized audio bytes.
- **DSP layer** — After the model generates left/right channels, a peak-normalization step ensures no channel exceeds 96% amplitude (preventing clipping). Audio is clipped to `[-1.0, 1.0]`, converted to 16-bit signed integers, and returned as raw PCM bytes.
- **ffmpeg** — Used in the training playbook (`deploy_raphael_train_z170n.yml`) for audio encoding and format conversion during model fine-tuning workflows.

---

## How It Is Deployed & Wired Together

### Playbooks

| Playbook | Target | Purpose |
|----------|--------|---------|
| `deploy-orin-kokoro.yml` | Jetson AGX Orin | Full TTS stack deploy |
| `deploy_raphael_train_z170n.yml` | z170n node | Training pipeline |

### Data Flow (Inference)

1. **Client** sends `POST /v1/audio/speech` with JSON payload:
   ```json
   { "input": "Hello world", "voice": "af_aoede", "response_format": "wav" }
   ```
2. **FastAPI** routes to the `synthesize()` handler, which calls `get_engine()` to retrieve the loaded Kokoro-82M model instance.
3. **Model** generates raw left/right float arrays representing the stereo waveform.
4. **DSP normalization** runs:
   - Computes `peak = max(|left|, |right|)` (with epsilon `1e-6` to avoid division by zero).
   - If `peak > 0.96`, scales both channels by `0.96 / peak`.
   - Clips both channels to `[-1.0, 1.0]`.
   - Stacks into a stereo array, multiplies by `32767.0`, casts to `int16`, and serializes to bytes.
5. **Response** returns the raw PCM audio bytes to the client.

### Health Check

`GET /health` returns a JSON object:

```json
{
  "status": "ok",
  "engine": "kokoro-82m",
  "voice": "af_aoede",
  "dsp": "<current DSP config>"
}
```

This allows monitoring tools or the lab-runner to verify the engine is loaded and responsive before dispatching synthesis requests.

### Training Pipeline

The `deploy_raphael_train_z170n.yml` playbook invokes `ffmpeg` via `subprocess.run()` to handle audio preprocessing—format conversion, resampling, or slicing—before feeding training data into the model fine-tuning loop.

---

## Key Design Decisions

- **Local-only inference** — No cloud TTS APIs; all synthesis runs on the Orin's GPU for privacy and latency.
- **Peak normalization at 96%** — Leaves headroom to prevent inter-sample clipping on downstream DACs without requiring a full limiter.
- **Single-model architecture** — One Kokoro instance is loaded at startup; no model hot-swapping or multi-voice routing is configured.
- **Default voice `af_aoede`** — Hardcoded as the default in the `SpeechRequest` Pydantic model; callers can override via the `voice` field.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 03:56 PM EST.*
