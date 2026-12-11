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
- **Index type:** `IVF298` (Inverted File Index with 298 centroids)
- **Output sample rate:** 40 kHz
- **Runtime:** CUDA GPU (`cuda:0`, `is_half=True`, CUDA graph capture disabled)
- **VRAM co-residency:** Shares GPU with `llama-server.service` (`--ctx-size 8192`) at ~10,485 / 11,264 MiB VRAM (~0.4 GiB headroom)
- **Port:** `8890`
- **Systemd unit:** `raphael-rvc.service`

### FastAPI Orchestration Layer (`deploy-orin-multimodal.yml`)

An Ansible playbook that deploys a FastAPI application on the Orin Nano. The app exposes a health endpoint (`/v1/health`) reporting `status: "ok"` and `voice_loaded` (checks whether the voice model file exists on disk). This is the entry point for the voice pipeline.

---

## How It Is Deployed & Wired Together

### Data Flow (Two-Hop Pipeline)

1. **Opener playback:** Pre-recorded audio clips are served from `/static/openers/` with `0 ms` latency, followed by a `380 ms` cadence pause. The spoken body is capped to the first 2 declarative sentences (up to 260 characters) and fetched in parallel while the opener plays.
2. **Hop 1 — Base synthesis:** Text is sent to `orin-nano:8880` (Kokoro-82M), which produces a 24 kHz mono WAV file.
3. **Hop 2 — Voice conversion:** The WAV is forwarded to `z170n:8890` (RVC v2), which applies the `great_sage_en` model to produce the final 40 kHz output in the target voice.

### Deployment Mechanics

- **Ansible playbooks** (`deploy-orin-multimodal.yml`) handle service installation, systemd unit creation, and FastAPI app deployment on the Orin Nano.
- **Systemd units** (`raphael-tts.service`, `raphael-rvc.service`) ensure each service starts on boot and restarts on failure.
- **GPU co-residency** on the Z170N requires careful VRAM budgeting — RVC and `llama-server` together consume ~10.5 GiB of the 11 GiB available, leaving minimal headroom. CUDA graph capture is disabled to reduce memory pressure.

### Recent Changes (from Git)

- **Harness state machine refactor:** The execution harness was refactored into a 4-phase state machine (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`), improving reliability of automated playbook runs.
- **RAG sync updates:** `sync_rag` now includes OtterWiki and sends deleted document paths during incremental syncs, keeping the knowledge base current.
- **Watchdog hardening:** 2-stage stall abort, ticket deduplication, max-seq IDs, and secret redaction were added to prevent runaway automation.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech | Core function of the pipeline — converts text into audible speech |
| **STT** | Speech-to-Text | Complementary pipeline (Whisper-based) for voice input |
| **RVC** | Retrieval-based Voice Conversion | Transforms generic TTS output into a specific target voice |
| **WAV** | Waveform Audio File Format | The audio container format used between pipeline hops |
| **IVF** | Inverted File Index | Indexing structure in RVC for efficient voice feature retrieval |
| **VRAM** | Video RAM | GPU memory — critically constrained on the Z170N |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform used for inference |
| **API** | Application Programming Interface | The FastAPI layer exposes HTTP endpoints for the pipeline |
| **GPU** | Graphics Processing Unit | Hardware accelerator for neural model inference |
| **RAG** | Retrieval-Augmented Generation | Knowledge sync ensures voice pipeline docs stay current |
| **IaC** | Infrastructure as Code | Ansible playbooks define the entire deployment declaratively |
| **MoE** | Mixture of Experts | Not used here, but relevant to the broader LLM stack on Z170N |
| **OOM** | Out of Memory | Key risk given tight VRAM budget on Z170N |
| **TTL** | Time to Live | Relevant for caching audio responses if added later |
| **AST** | Abstract Syntax Tree | Used by the repo mapper tool, not directly in voice pipeline |
| **KV-cache** | Key-Value Cache | GPU memory consumed by `llama-server` context, competing with RVC |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 02:38 PM EST.*
