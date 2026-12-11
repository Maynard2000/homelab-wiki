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

The playbook also handles voice file validation (`os.path.exists(VOICE_PATH)`) to confirm model assets are present before marking the service healthy.

---

## How It Is Deployed & Wired Together

### Data Flow (Two-Hop Pipeline)

1. **Opener playback** — Pre-recorded audio clips served from `/static/openers/` at `0ms` latency, followed by a `380ms` cadence pause. Whisper `word_end` trimming ensures clean transitions.
2. **Hop 1 — Base synthesis** — Text is sent to `orin-nano:8880` (Kokoro-82M). The spoken body is capped to the first 2 declarative sentences (up to 260 characters) and fetched in parallel while the opener plays.
3. **Hop 2 — Voice conversion** — Kokoro's 24 kHz WAV output is forwarded to `z170n:8890` (RVC v2), which applies the `great_sage_en` model to produce the final 40 kHz target-voice audio.

### Deployment Mechanics

- **Ansible playbook:** `homelab-iac/playbooks/deploy-orin-multimodal.yml` provisions the Orin Nano with the FastAPI app, systemd unit, and voice assets.
- **Systemd units:**
  - `raphael-tts.service` on `orin-nano` — manages the Kokoro process on port `8880`.
  - `raphael-rvc.service` on `z170n` — manages the RVC inference server on port `8890`.
- **GPU sharing:** On `z170n`, RVC and `llama-server` co-reside on the same GPU. VRAM budget is tight (~0.4 GiB headroom), so CUDA graph capture is disabled to reduce memory fragmentation.
- **Recent hardening (commits `dac8ccd`, `3b90bcc`):** The harness now uses a 4-phase state machine (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`) with 2-stage stall abort, ticket deduplication, max-seq IDs, and secret redaction — ensuring voice pipeline calls are safely orchestrated without leaking credentials.

### Port Summary

| Service | Host | Port |
|---|---|---|
| Kokoro TTS | `orin-nano` | `8880` |
| RVC v2 | `z170n` | `8890` |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech | Core capability — converts text into audible speech locally without cloud APIs. |
| **STT** | Speech-to-Text | Complementary pipeline (Whisper-based) referenced in the multimodal stack; enables voice input. |
| **RVC** | Retrieval-based Voice Conversion | Transforms generic TTS output into a specific target voice using a trained model + index. |
| **IVF** | Inverted File (index) | Data structure used by RVC's `.index` file to efficiently retrieve similar audio features during conversion. |
| **WAV** | Waveform Audio File Format | Uncompressed audio container used for intermediate and final outputs. |
| **VRAM** | Video RAM | GPU memory; critically constrained on `z170n` where RVC and llama-server share ~11 GiB. |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform; both TTS and RVC rely on CUDA for inference acceleration. |
| **API** | Application Programming Interface | The FastAPI layer exposes HTTP endpoints for health checks and synthesis requests. |
| **IaC** | Infrastructure as Code | Ansible playbooks (`deploy-orin-multimodal.yml`) define the entire voice stack declaratively. |
| **AST** | Abstract Syntax Tree | Referenced in the wiki planner's repo-mapper context; not directly used in voice but part of the broader toolchain. |
| **KV-cache** | Key-Value Cache | GPU memory technique used by `llama-server`; its `--ctx-size 8192` setting competes with RVC for VRAM. |
| **OOM** | Out of Memory | The primary risk on `z170n` — tight VRAM headroom means an OOM crash would take down both llama-server and RVC. |
| **MoE** | Mixture of Experts | Not used in this pipeline, but relevant to the broader homelab LLM stack that shares GPU resources. |
| **PXE** | Preboot Execution Environment | Not used here; listed for completeness as a common homelab TLA unrelated to voice. |
| **TTL** | Time To Live | Could apply to

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 10:49 AM EST.*
