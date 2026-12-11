# Voice Optimization Playbooks

## Overview

The Voice Optimization Playbooks are Ansible-driven automation tools that deploy and manage a local speech pipeline in the homelab. The system spans **three nodes** and delivers a full text-to-speech (TTS) workflow: base prosody synthesis on the Jetson Orin, neural voice conversion on the Z170N, and orchestration through a FastAPI service layer. A supporting playbook handles training workflows and audio post-processing via `ffmpeg`.

---

## Installed & Configured Components

| Node (`IP`) | Service | Role |
|---|---|---|
| `orin-nano` (see inventory) | `raphael-tts.service` | Kokoro-82M base TTS synthesis |
| `z170n` (see inventory) | `raphael-rvc.service` | RVC v2 neural voice conversion |
| `orin-nano` (see inventory) | `deploy-orin-multimodal.yml` | Ansible deploy playbook |

> **Pruned from prior wiki:** Nginx, Prometheus, Grafana, Kubernetes, RabbitMQ, Redis, PostgreSQL, Fluentd, Elasticsearch, and Kibana do **not** appear in any canonical playbook or RAG snippet for this subsystem. They have been removed as stale references.

---

## What Each Component Does (Plain English)

### Kokoro-82M (Base Prosody Synthesis)

A compact neural TTS model (82 million parameters) that converts text input into speech audio. It runs locally on the Orin's GPU, avoiding cloud dependencies.

- **Voice:** `af_aoede`
- **Speed:** `0.94`
- **Output:** 24 kHz mono WAV
- **Latency:** ~1.7 s synthesis time
- **Port:** `8880`

### RVC v2 (Neural Voice Conversion)

A Retrieval-based Voice Conversion model that transforms Kokoro's generic output into a specific target voice. The model was trained on 68 verified Mallorie Rodak English dub clips over 400 epochs.

- **Model files:** `great_sage_en.pth` + `great_sage_en.index`
- **Architecture:** IVF298, 40 kHz
- **Runtime:** CUDA GPU (`cuda:0`, `is_half=True`, CUDA graph capture disabled)
- **VRAM co-residency:** Shares GPU with `llama-server.service` (`--ctx-size 8192`) at ~10,485 / 11,264 MiB (~0.4 GB headroom)
- **Port:** `8890`

### FastAPI Service Layer

Wraps the TTS model in HTTP endpoints:

- `GET /health` — returns engine status, active voice, and DSP config
- `POST /v1/audio/speech` — accepts JSON body with `input` (text), `voice` (default `af_aoede`), and `response_format` (default `wav`), returns synthesized audio bytes

### Pipeline Orchestration (Voice Pipeline)

The full spoken-output pipeline operates in coordinated hops:

1. **Opener playback** — Whisper `word_end` trimming serves pre-rendered openers from `/static/openers/` at 0 ms, followed by a 380 ms cadence pause. The spoken body is capped to the first 2 declarative sentences (up to 260 characters) and fetched in parallel while the opener plays.
2. **Hop 1 — Base synthesis** (`orin-nano:8880`) — Kokoro-82M generates prosody audio.
3. **Hop 2 — Voice conversion** (`z170n:8890`) — RVC v2 converts to target voice.

### DSP Layer

After model generation, a peak-normalization step ensures no channel exceeds 96% amplitude (preventing clipping). Audio is clipped to `[-1.0, 1.0]`.

### Supporting Tools

- **NumPy** — DSP processing (peak normalization, stereo mixing)
- **ffmpeg** — Audio encoding/conversion in training pipelines
- **Ansible** — Automation engine orchestrating all deploys

---

## How It Is Deployed & Wired Together

### Deployment

The primary deployment uses the Ansible playbook `homelab-iac/playbooks/deploy-orin-multimodal.yml`, which:

- Installs the Kokoro-82M model and voice files to the Orin
- Configures the FastAPI application with health and speech endpoints
- Verifies voice model presence (`os.path.exists(VOICE_PATH)`)
- Sets up the service to return `{"status": "ok", "voice_loaded": true}` on health checks

### Data Flow

```
Text Input
  → FastAPI POST /v1/audio/speech (orin-nano:8880)
    → Kokoro-82M synthesis (24 kHz mono WAV)
      → RVC v2 conversion (z170n:8890, 40 kHz)
        → DSP peak normalization
          → Audio output
```

### Port Map

| Service | Port | Node |
|---|---|---|
| Kokoro TTS (`raphael-tts.service`) | `8880` | `orin-nano` |
| RVC Voice Conversion (`raphael-rvc.service`) | `8890` | `z170n` |

### Systemd Units

- **`raphael-tts.service`** — Runs the Kokoro-82M FastAPI server on `orin-nano`
- **`raphael-rvc.service`** — Runs the RVC v2 conversion server on `z170n`

### Recent Changes (from Git)

- **Harness refactor:** 4-phase state machine (`PLAN→VALIDATE→EXECUTE→UPDATE_STATE`) governs tool execution safety
- **Tool safety invariant:** Synced with `harness_policy.MUTATING_TOOLS` to prevent unauthorized mutations
- **Watchdog hardening:** 2-stage stall abort, ticket dedup, max-seq IDs, and secret redaction
- **RAG sync:** OtterWiki included in `sync_rag`; Qdrant synced on every commit; deleted document paths sent during incremental sync

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech | Core capability — converts text to audible speech locally |
| **STT** | Speech-to-Text | Companion service (Whisper) for the reverse direction |
| **RVC** | Retrieval-based Voice Conversion | Transforms generic TTS output into a specific target voice |
| **DSP** | Digital Signal Processing | Peak normalization and clipping prevention |
| **WAV** | Waveform Audio File Format | Output container format for synthesized audio |
| **IVF** | Inverted File (index) | RVC index structure (`IVF298`) for efficient voice matching |
| **VRAM** | Video RAM | GPU memory shared between TTS and LLM inference |
| **CUDA** | Compute Unified Device Architecture | NVIDIA GPU computing platform used for inference |
| **API** | Application Programming Interface | HTTP interface exposing TTS endpoints |
| **DSP** | Digital Signal Processing | NumPy-based audio post-processing |
| **IaC** | Infrastructure as Code | Ansible playbooks define all deployments declaratively |
| **RAG** | Retrieval-Augmented Generation | Knowledge sync pipeline that indexes voice docs |
| **KV-cache** | Key-Value Cache | LLM memory context (`--ctx-size 8192`) co-resident on GPU |
| **OOM** | Out of Memory | Critical risk given tight VRAM co-residency (~0.4 GB headroom) |
| **MoE** | Mixture of Experts | Not used here, but relevant to model architecture awareness |
| **TTL** | Time to Live | Not directly used in voice pipeline, but relevant to cache/RAG freshness |
| **AST** | Abstract Syntax Tree | Used by repo mapper tooling, not directly in

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 03:20 AM EST.*
