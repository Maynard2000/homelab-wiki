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
- **Index type:** `IVF298` (inverted file index for retrieval-based pitch matching)
- **Output sample rate:** 40 kHz
- **Runtime:** CUDA GPU (`cuda:0`, `is_half=True`, CUDA graph capture disabled)
- **VRAM co-residency:** Shares GPU with `llama-server.service` (`--ctx-size 8192`) at ~10,485 / 11,264 MiB VRAM (~0.4 GiB headroom)
- **Port:** `8890`
- **Systemd unit:** `raphael-rvc.service`

### FastAPI Orchestration Layer (`deploy-orin-multimodal.yml`)

An Ansible playbook that deploys a FastAPI application on the Orin Nano. The app exposes health and synthesis endpoints, checks voice model availability on startup (`voice_loaded` flag), and coordinates the two-hop pipeline.

---

## How It Is Deployed & Wired Together

### Deployment Flow

1. **Ansible playbook** (`deploy-orin-multimodal.yml`) pushes the FastAPI app and systemd unit files to `orin-nano`.
2. **Systemd units** (`raphael-tts.service`, `raphael-rvc.service`) ensure each model process starts on boot and restarts on failure.
3. **Playbook idempotency:** The FastAPI health endpoint returns `{"status": "ok", "voice_loaded": os.path.exists(VOICE_PATH)}` so Ansible can verify successful deployment.

### Audio Pipeline Data Flow

The voice pipeline operates as a two-hop synthesis chain with an opener pre-fetch:

1. **Opener playback:** Pre-recorded audio clips are served from `/static/openers/` with `0ms` latency, followed by a `380ms` cadence pause. Whisper `word_end` trimming ensures natural transitions.
2. **Body text capping:** The spoken body is limited to the first 2 declarative sentences (up to 260 characters) and fetched in parallel while the opener plays.
3. **Hop 1 — Kokoro TTS** (`orin-nano:8880`): Text → 24 kHz mono WAV prosody synthesis.
4. **Hop 2 — RVC v2** (`z170n:8890`): WAV → neural voice conversion to target voice at 40 kHz output.

### Port Summary

| Service | Port | Node |
|---|---|---|
| Kokoro TTS | `8880` | `orin-nano` |
| RVC v2 | `8890` | `z170n` |

### Recent Changes (from Git)

- **Harness refactor:** Extracted a 4-phase state machine (`PLAN→VALIDATE→EXECUTE→UPDATE_STATE`) governing how voice-related tool calls are orchestrated.
- **Tool safety invariant:** Synced with `harness_policy.MUTATING_TOOLS` to prevent unsafe operations during synthesis.
- **Watchdog hardening:** 2-stage stall abort and ticket dedup prevent hung synthesis jobs from blocking the pipeline.
- **RAG sync:** `sync_rag` now includes OtterWiki and sends deleted document paths during incremental sync, keeping voice documentation current.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech | Core function of the pipeline — converts written text into audible speech. |
| **STT** | Speech-to-Text | The inverse pipeline; referenced in wiki planner alongside TTS for full voice I/O. |
| **RVC** | Retrieval-based Voice Conversion | The model that transforms generic TTS output into a specific target voice using a retrieval index. |
| **IVF** | Inverted File (index) | Data structure used by RVC's `.index` file to quickly find matching audio features during conversion. |
| **WAV** | Waveform Audio File Format | The uncompressed audio container used between pipeline hops. |
| **VRAM** | Video Random-Access Memory | GPU memory; RVC and llama-server share ~10.5 GiB of 11 GiB, leaving tight headroom. |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform; both TTS and RVC run on CUDA for acceleration. |
| **API** | Application Programming Interface | The FastAPI layer exposes HTTP endpoints for synthesis and health checks. |
| **IaC** | Infrastructure as Code | Ansible playbooks are the IaC mechanism — declarative, version-controlled server configuration. |
| **RAG** | Retrieval-Augmented Generation | Voice docs are synced into the RAG store so the assistant can reference pipeline details. |
| **AST** | Abstract Syntax Tree | Used by the repo mapper tool alongside wiki services; structural code representation. |
| **GPU** | Graphics Processing Unit | Hardware accelerator running neural models locally instead of cloud APIs. |
| **Hz / kHz** | Hertz / kilohertz | Sample rate unit; 24 kHz (Kokoro output) vs 40 kHz (RVC output) affects audio fidelity. |
| **CUDA graph** | CUDA Graph Capture | A GPU optimization that pre-records kernel sequences; disabled here due to co-residency constraints. |
| **Systemd unit** | — | Linux service manager configuration ensuring models auto-start and restart on failure. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 05:52 AM EST.*
