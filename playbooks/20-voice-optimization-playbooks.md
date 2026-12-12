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
- **Index type:** `IVF298` (inverted file index for retrieval-based feature matching)
- **Output sample rate:** 40 kHz
- **Runtime:** CUDA GPU (`cuda:0`, `is_half=True`, CUDA graph capture disabled)
- **VRAM co-residency:** Shares GPU with `llama-server.service` (`--ctx-size 8192`) at ~10,485 / 11,264 MiB VRAM (~0.4 GiB headroom)
- **Port:** `8890`
- **Systemd unit:** `raphael-rvc.service`

### FastAPI Service Layer (`deploy-orin-multimodal.yml`)

An Ansible playbook that deploys a FastAPI application on the Orin Nano. The service exposes health and voice endpoints:

- `GET /health` — returns `{"status": "ok", "voice_loaded": <bool>}`
- `POST /v1/...` — synthesis endpoint (voice generation trigger)

The playbook ensures the voice model file exists on disk and the service is running before reporting healthy.

---

## How It Is Deployed & Wired Together

### Data Flow (Two-Hop Pipeline)

1. **Opener playback** — Pre-recorded audio clips served from `/static/openers/` at `0ms` latency, followed by a `380ms` cadence pause. Whisper `word_end` trimming ensures natural timing.
2. **Body synthesis** — The spoken body is capped to the first 2 declarative sentences (up to 260 characters) and fetched in parallel while the opener plays.
3. **Hop 1** — Text is sent to `orin-nano:8880` (Kokoro-82M) which produces a 24 kHz mono WAV with generic prosody.
4. **Hop 2** — The WAV is forwarded to `z170n:8890` (RVC v2) which applies voice conversion to produce the final target-voice output at 40 kHz.

### Ports & Services

- `orin-nano:8880` — Kokoro TTS engine (HTTP)
- `z170n:8890` — RVC voice conversion engine (HTTP)
- FastAPI health/synthesis endpoint on `orin-nano` (port defined in playbook)

### Systemd Units

- `raphael-tts.service` — manages the Kokoro process on `orin-nano`
- `raphael-rvc.service` — manages the RVC process on `z170n`
- `llama-server.service` — co-resident on `z170n` GPU (shares VRAM budget)

### Ansible Playbook

`homelab-iac/playbooks/deploy-orin-multimodal.yml` handles:
- Deploying the FastAPI app to `orin-nano`
- Verifying voice model file presence (`os.path.exists(VOICE_PATH)`)
- Ensuring systemd service is active and healthy

### Recent Hardening (from Git history)

- **2-stage stall abort** in the watchdog prevents hung synthesis jobs
- **Ticket dedup and max-seq IDs** ensure no duplicate voice jobs are queued
- **Secret redaction** prevents sensitive parameters (e.g., `F0_UP_KEY`) from leaking into logs
- **4-phase state machine** (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`) governs the harness execution flow for voice tasks
- **`sync_rag`** now includes OtterWiki and sends deleted document paths during incremental sync, keeping the voice pipeline's knowledge base current

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech | Core function of the pipeline — converts text to audible speech |
| **STT** | Speech-to-Text | Complementary pipeline (Whisper-based) for voice input |
| **RVC** | Retrieval-based Voice Conversion | Transforms generic TTS output into a specific target voice using feature retrieval |
| **IVF** | Inverted File (index) | Data structure (`IVF298`) enabling fast approximate nearest-neighbor search in the RVC model |
| **WAV** | Waveform Audio File Format | Uncompressed audio container used for intermediate pipeline output |
| **VRAM** | Video RAM | GPU memory — RVC and llama-server share ~11 GiB on `z170n` with tight headroom |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform used for model inference |
| **API** | Application Programming Interface | HTTP endpoints exposed by FastAPI for health checks and synthesis |
| **IaC** | Infrastructure as Code | Ansible playbooks define the entire voice stack declaratively |
| **RAG** | Retrieval-Augmented Generation | Knowledge sync (`sync_rag`) keeps pipeline documentation current |
| **AST** | Abstract Syntax Tree | Used by the repo mapper to understand code structure alongside voice services |
| **KV-cache** | Key-Value Cache | GPU memory consumed by `llama-server`'s context window (`--ctx-size 8192`), competing with RVC for VRAM |
| **OOM** | Out of Memory | Critical risk on `z170n` — only ~0.4 GiB VRAM headroom between RVC and llama-server |
| **F0** | Fundamental Frequency (pitch) | `F0_UP_KEY` parameter controls pitch shifting during voice conversion |
| **Hz / kHz** | Hertz / kilohertz | Sample rates — Kokoro outputs 24 kHz, RVC outputs 40 kHz |
| **GPU** | Graphics Processing Unit | Hardware accelerator running both TTS and voice conversion models |
| **HTTP** | HyperText Transfer

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 02:02 AM EST.*
