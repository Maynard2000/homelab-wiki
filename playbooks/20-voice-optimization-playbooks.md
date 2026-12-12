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
- **Co-residency:** Shares the Z170N GPU with `llama-server.service` (`--ctx-size 8192`) at ~10,485 / 11,264 MiB VRAM (~0.4 GB headroom)
- **Port:** `8890`
- **Systemd unit:** `raphael-rvc.service`

### FastAPI Orchestration Layer (`deploy-orin-multimodal.yml`)

An Ansible playbook that deploys a FastAPI application on the Orin Nano. The app exposes health-check and synthesis endpoints (e.g., `/v1/...`) and verifies voice model availability at startup via `os.path.exists(VOICE_PATH)`.

---

## How It Is Deployed & Wired Together

### Deployment Flow

1. **Ansible playbook** (`deploy-orin-multimodal.yml`) pushes the FastAPI app and systemd unit files to `orin-nano`.
2. **`raphael-tts.service`** starts Kokoro-82M on port `8880`.
3. **`raphael-rvc.service`** starts RVC v2 on `z170n` port `8890`.
4. The FastAPI layer on the Orin calls Kokoro first, then forwards the WAV to RVC for voice conversion.

### Data Flow (Two-Hop Pipeline)

1. **Opener playback** — Pre-recorded audio clips are served from `/static/openers/` at `0 ms` latency, followed by a `380 ms` cadence pause. Whisper `word_end` trimming ensures natural timing.
2. **Hop 1 — Base synthesis** — Text is sent to `orin-nano:8880` (Kokoro-82M). The spoken body is capped to the first 2 declarative sentences (up to 260 characters) and fetched in parallel while the opener plays.
3. **Hop 2 — Voice conversion** — The 24 kHz WAV from Hop 1 is sent to `z170n:8890` (RVC v2), which applies the `great_sage_en` model to produce the final 40 kHz output in the target voice.

### Recent Changes (from Git)

- **Harness refactor:** The automation harness was refactored into a 4-phase state machine (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`), improving reliability of playbook execution.
- **Tool safety invariant:** A safety check now syncs with `harness_policy.MUTATING_TOOLS` to prevent unintended side effects during voice pipeline operations.
- **Watchdog hardening:** 2-stage stall abort logic and ticket deduplication ensure the pipeline doesn't hang indefinitely.
- **RAG sync:** `sync_rag` now includes OtterWiki and sends deleted document paths during incremental sync, keeping voice-related documentation current in the knowledge base.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech | The core capability: converting written text into spoken audio locally, no cloud needed. |
| **STT** | Speech-to-Text | The inverse pipeline (Whisper-based); referenced in the broader voice subsystem. |
| **RVC** | Retrieval-based Voice Conversion | The model that transforms generic TTS output into a specific target voice using a retrieval index. |
| **IVF** | Inverted File (index) | The `IVF298` index type used by RVC to efficiently find matching audio features during conversion. |
| **WAV** | Waveform Audio File Format | The uncompressed audio format used between pipeline hops (24 kHz and 40 kHz). |
| **VRAM** | Video Random-Access Memory | GPU memory; RVC and llama-server share ~10.5 GB of 11 GB VRAM on the Z170N. |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform; both TTS and RVC run on CUDA-accelerated GPUs. |
| **API** | Application Programming Interface | The FastAPI layer exposes HTTP endpoints for the pipeline. |
| **IaC** | Infrastructure as Code | Ansible playbooks define the entire voice stack declaratively. |
| **RAG** | Retrieval-Augmented Generation | The knowledge system that indexes voice pipeline docs for AI-assisted troubleshooting. |
| **AST** | Abstract Syntax Tree | Used by the repo mapper tool to understand code structure across the homelab. |
| **MoE** | Mixture of Experts | A model architecture concept; relevant to understanding why compact models like Kokoro-82M punch above their weight. |
| **OOM** | Out of Memory | A critical risk on the Z170N where RVC and llama-server compete for VRAM with only ~0.4 GB headroom. |
| **TTL** | Time to Live | Relevant for caching and session management in the FastAPI orchestration layer. |
| **F0** | Fundamental Frequency (pitch) | The `F0_UP_KEY` parameter shifts pitch during voice conversion. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 05:08 PM EST.*
