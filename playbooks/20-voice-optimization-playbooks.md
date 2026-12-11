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
- **DSP layer** — After the model generates left/right channels, a peak-normalization step ensures no channel exceeds 96% amplitude (preventing clipping). Audio is clipped to `[-1.0, 1.0]`, then scaled to 16-bit integer PCM (`× 32767`) and returned as raw bytes.
- **ffmpeg** — Used in the training playbook (`deploy_raphael_train_z170n.yml`) for audio encoding and format conversion during model fine-tuning workflows.

---

## How It Is Deployed & Wired Together

### Playbooks

| Playbook | Target | Purpose |
|----------|--------|---------|
| `deploy-orin-kokoro.yml` | Jetson AGX Orin | Deploy Kokoro-82M + FastAPI TTS service |
| `deploy_raphael_train_z170n.yml` | Z170N node | Training workflows with ffmpeg post-processing |

### Data Flow

1. **Client request** → `POST /v1/audio/speech` with JSON payload (`input`, `voice`, `response_format`).
2. **FastAPI handler** → calls `get_engine()` to load or retrieve the Kokoro-82M model instance.
3. **Model inference** → generates left and right audio channels as NumPy float arrays.
4. **DSP normalization** → computes `np.max(np.abs(channel))` for each channel; if peak > 0.96, scales both channels by `0.96 / peak`.
5. **Output encoding** → clips to `[-1.0, 1.0]`, stacks into stereo, multiplies by 32767, casts to `int16`, and returns raw bytes.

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

This endpoint serves as a liveness probe and quick reference for the active voice and DSP settings.

### Training Pipeline

The `deploy_raphael_train_z170n.yml` playbook invokes `ffmpeg` via `subprocess.run()` for audio encoding tasks during training data preparation and model fine-tuning on the Z170N node.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | The core capability — converts written text into spoken audio locally, no cloud needed |
| **DSP** | Digital Signal Processing | The normalization and clipping logic that ensures clean, non-clipping audio output |
| **API** | Application Programming Interface | The HTTP interface (FastAPI) that lets other services request speech synthesis |
| **PCM** | Pulse-Code Modulation | The raw digital audio format (16-bit int) returned by the service |
| **WAV** | Waveform Audio File Format | The default response format — a standard uncompressed audio container |
| **GPU** | Graphics Processing Unit | The Orin's GPU accelerates Kokoro-82M inference for low-latency synthesis |
| **JSON** | JavaScript Object Notation | The request/response format for the FastAPI endpoints |
| **IaC** | Infrastructure as Code | Ansible playbooks are the IaC layer — declarative, version-controlled deploys |

**Key Concepts:**

- **Peak normalization** — Scaling audio so the loudest sample hits 96% of maximum amplitude. This prevents distortion while maximizing volume without clipping.
- **Stereo stacking** — Combining left and right channels into a single interleaved array (`np.stack(..., axis=-1)`) for proper two-channel audio output.
- **Voice identifier** — The default voice `af_aoede` selects a specific speaker profile within Kokoro-82M's model weights.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 10:47 PM EST.*
