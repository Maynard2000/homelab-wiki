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
- **Architecture:** `IVF298`
- **Output sample rate:** 40 kHz
- **Runtime:** CUDA GPU (`cuda:0`, `is_half=True`, CUDA graph capture disabled)
- **Port:** `8890`
- **Systemd unit:** `raphael-rvc.service`
- **VRAM co-residency:** Runs alongside `llama-server.service` (`--ctx-size 8192`) at ~10,485 / 11,264 MiB VRAM (~0.4 GiB headroom)

### FastAPI Service Layer (`deploy-orin-multimodal.yml`)

An Ansible playbook that deploys a FastAPI application on the Orin Nano. The service exposes health and voice endpoints:

- `GET /health` — returns `{"status": "ok", "voice_loaded": <bool>}`
- `POST /v1/...` — synthesis request endpoints

The playbook checks for voice model presence via `os.path.exists(VOICE_PATH)` before reporting healthy.

---

## End-to-End Audio Pipeline (Data Flow)

The full voice output pipeline follows a two-hop architecture with an opener/body split:

1. **Opener playback** — Pre-recorded or Whisper `word_end`-trimmed audio served from `/static/openers/` at `0ms` latency, followed by a `380ms` cadence pause. The spoken body is capped to the first 2 declarative sentences (up to 260 characters) and fetched in parallel while the opener plays.

2. **Hop 1 — Base Prosody Synthesis** (`orin-nano:8880`) — Kokoro-82M generates raw speech audio from text. Output is 24 kHz mono WAV with ~1.7 s synthesis latency.

3. **Hop 2 — Neural Voice Conversion** (`z170n:8890`) — RVC v2 receives the 24 kHz WAV and converts it to the target voice at 40 kHz output. The `F0_UP_KEY` parameter controls pitch shifting.

---

## How It Is Deployed & Wired Together

### Deployment Mechanism

- **IaC tool:** Ansible playbooks in `homelab-iac/playbooks/`
- **Primary playbook:** `deploy-orin-multimodal.yml` — provisions the Orin Nano with the TTS service and FastAPI layer
- **Voice training:** Separate playbook handles RVC model training workflows and `ffmpeg` post-processing

### Service Wiring

| From | To | Protocol / Port |
|---|---|---|
| FastAPI (Orin) | Kokoro TTS | HTTP `:8880` |
| Kokoro output | RVC (Z170N) | HTTP `:8890` |

- Both services run as **systemd units** (`raphael-tts.service`, `raphael-rvc.service`)
- RVC runs on CUDA with half-precision (`is_half=True`) for memory efficiency
- CUDA graph capture is disabled to avoid instability during co-residency with LLM inference

### Recent Hardening & Refactors

From recent commits:

- **4-phase state machine** extracted in the harness: `PLAN → VALIDATE → EXECUTE → UPDATE_STATE`
- **2-stage stall abort** added to the watchdog with ticket dedup and max-seq IDs
- **Secret redaction** applied to sensitive parameters (e.g., `F0_UP_KEY`)
- **Incremental RAG sync** now sends deleted document paths and includes OtterWiki in `sync_rag`

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech | The core capability — converts written text into spoken audio locally |
| **STT** | Speech-to-Text | Complementary pipeline (Whisper) that converts audio back to text |
| **RVC** | Retrieval-based Voice Conversion | Transforms generic TTS output into a specific target voice identity |
| **WAV** | Waveform Audio File Format | The uncompressed audio container used between pipeline stages |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform — enables fast neural inference |
| **IaC** | Infrastructure as Code | Ansible playbooks define the entire voice stack declaratively |
| **VRAM** | Video Random-Access Memory | GPU memory — tight budget (~0.4 GiB headroom) on Z170N |
| **F0** | Fundamental Frequency | Pitch of the voice; `F0_UP_KEY` shifts pitch during conversion |
| **IVF** | Inverted File Index | Index structure used by RVC for efficient voice retrieval |
| **API** | Application Programming Interface | The FastAPI layer exposes HTTP endpoints for synthesis requests |
| **LLM** | Large Language Model | `llama-server` co-resides on Z170N, competing for VRAM |
| **RAG** | Retrieval-Augmented Generation | Knowledge sync pipeline that indexes voice docs for search |
| **KV-cache** | Key-Value Cache | GPU memory used by LLM context; impacts available VRAM for RVC |
| **MoE** | Mixture of Experts | Architecture pattern relevant to model sizing decisions |
| **OOM** | Out of Memory | Critical failure mode when VRAM is exhausted during co-residency |
| **TTL** | Time to Live | Cache/record expiry — relevant for opener audio caching |
| **AST** | Abstract Syntax Tree | Used by the repo mapper tool that indexes code structure |
| **Hz / kHz** | Hertz / Kilohertz | Sample rate — 24 kHz (Kokoro output) vs 40 kHz (RVC output) |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 07:05 AM EST.*
