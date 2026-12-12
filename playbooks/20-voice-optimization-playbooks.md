# Voice Optimization Playbooks

## Overview

The Voice Optimization Playbooks are Ansible-driven automation tools that deploy and manage a local speech pipeline across the homelab. The system delivers a full text-to-speech (TTS) workflow: base prosody synthesis on the Jetson Orin Nano, neural voice conversion on the Z170N, and orchestration through a FastAPI service layer. A supporting playbook handles training workflows and audio post-processing via `ffmpeg`.

---

## Installed & Configured Components

| Node (`IP`) | Service / Playbook | Role |
|---|---|---|
| `orin-nano` | `raphael-tts.service` | Kokoro-82M base TTS synthesis |
| `z170n` (`:8890`) | `raphael-rvc.service` | RVC v2 neural voice conversion |
| `orin-nano` | `deploy-orin-multimodal.yml` | Ansible deploy playbook |

> **Pruned from prior wiki:** Nginx, Prometheus, Grafana, Kubernetes, RabbitMQ, Redis, PostgreSQL, Fluentd, Elasticsearch, and Kibana do **not** appear in any canonical playbook or RAG snippet for this subsystem. They have been removed as stale references.

---

## What Each Component Does (Plain English)

### Kokoro-82M — Base Prosody Synthesis (`orin-nano:8880`)

A compact neural TTS model (82 million parameters) that converts text input into speech audio. It runs locally on the Orin's GPU, avoiding cloud dependencies.

- **Voice:** `af_aoede`
- **Speed:** `0.94`
- **Output:** 24 kHz mono WAV
- **Latency:** ~1.7 s synthesis time
- **Port:** `8880`
- **Systemd unit:** `raphael-tts.service`

### RVC v2 — Neural Voice Conversion (`z170n:8890`)

A Retrieval-based Voice Conversion model that transforms Kokoro's generic output into a specific target voice. The model was trained on 68 verified Mallorie Rodak English dub clips over 400 epochs.

- **Model files:** `great_sage_en.pth` + `great_sage_en.index`
- **Index type:** `IVF298` (inverted file index for retrieval-based pitch/timbre matching)
- **Output sample rate:** 40 kHz
- **Runtime:** CUDA GPU (`cuda:0`, `is_half=True`, CUDA graph capture disabled)
- **VRAM co-residency:** Shares GPU with `llama-server.service` (`--ctx-size 8192`) at ~10,485 / 11,264 MiB VRAM (~0.4 GiB headroom)
- **Port:** `8890`
- **Systemd unit:** `raphael-rvc.service`

### FastAPI Orchestration Layer (`deploy-orin-multimodal.yml`)

An Ansible playbook that deploys a FastAPI application on the Orin Nano. The app exposes health and synthesis endpoints:

- `GET /health` — returns `{"status": "ok", "voice_loaded": <bool>}`
- `POST /v1/...` — synthesis endpoint that chains Kokoro → RVC

The playbook also handles voice file validation (`os.path.exists(VOICE_PATH)`) at deploy time.

---

## How It Is Deployed & Wired Together

### Data Flow (Two-Hop Pipeline)

1. **Opener playback** — Pre-recorded audio clips served from `/static/openers/` at `0ms` latency, followed by a `380ms` cadence pause. Whisper `word_end` trimming ensures natural pacing.
2. **Hop 1 — Base synthesis** — Text is sent to `orin-nano:8880`. Kokoro-82M generates a 24 kHz mono WAV (~1.7 s). The spoken body is capped to the first 2 declarative sentences (up to 260 characters) and fetched in parallel while the opener plays.
3. **Hop 2 — Voice conversion** — The WAV is forwarded to `z170n:8890`. RVC v2 applies the `great_sage_en` model to produce the final target-voice audio at 40 kHz.

### Ports & Services

- `orin-nano:8880` — Kokoro-82M TTS engine (`raphael-tts.service`)
- `z170n:8890` — RVC v2 conversion engine (`raphael-rvc.service`)
- `z170n` also runs `llama-server.service` with `--ctx-size 8192` (shared GPU)

### Deployment Mechanism

- **Playbook:** `homelab-iac/playbooks/deploy-orin-multimodal.yml`
- **Scope:** Deploys the FastAPI app, validates voice model files exist, configures systemd units
- **Idempotency:** Health check confirms `voice_loaded` status post-deploy

### Recent Changes (from Git)

- **Harness refactor:** Extracted a 4-phase state machine (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`) for tool execution safety
- **Tool safety invariant:** Synced with `harness_policy.MUTATING_TOOLS` to prevent unauthorized mutations
- **Watchdog hardening:** 2-stage stall abort, ticket dedup, max-seq IDs, and secret redaction
- **RAG sync:** `sync_rag` now includes OtterWiki and sends deleted document paths during incremental sync; Qdrant synced on every commit

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech | Core function of the pipeline — converts text to audible speech |
| **STT** | Speech-to-Text | Complementary service (Faster-Whisper) that converts audio back to text |
| **RVC** | Retrieval-based Voice Conversion | Transforms generic TTS output into a specific target voice using indexed audio features |
| **IVF** | Inverted File (index) | Data structure (`IVF298`) that speeds up nearest-neighbor retrieval during voice conversion |
| **WAV** | Waveform Audio File Format | Uncompressed audio container used for intermediate pipeline output |
| **VRAM** | Video RAM | GPU memory — critically constrained since RVC and llama-server share the same GPU |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform used for inference acceleration |
| **API** | Application Programming Interface | The FastAPI layer exposes HTTP endpoints for synthesis requests |
| **IaC** | Infrastructure as Code | Ansible playbooks define the entire deployment declaratively |
| **RAG** | Retrieval-Augmented Generation | Knowledge retrieval system synced with voice pipeline docs |
| **KV-cache** | Key-Value Cache | GPU memory used by llama-server's context window (`--ctx-size 8192`) |
| **OOM** | Out of Memory | Risk when VRAM is exhausted — only ~0.4 GiB headroom on z170n |
| **AST** | Abstract Syntax Tree | Used by the repo mapper tool alongside wiki services |
| **F0** | Fundamental Frequency (pitch) | `F0_UP_KEY` parameter shifts pitch during voice conversion |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 10:17 PM EST.*
