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
- **Index type:** `IVF298` (Inverted File index with 298 centroids for fast retrieval)
- **Output sample rate:** 40 kHz
- **Runtime:** CUDA GPU (`cuda:0`, `is_half=True`), CUDA graph capture disabled
- **Co-residency:** Shares the Z170N GPU with `llama-server.service` (`--ctx-size 8192`) at ~10,485 / 11,264 MiB VRAM (~0.4% headroom)
- **Port:** `8890`
- **Systemd unit:** `raphael-rvc.service`

### FastAPI Orchestration Layer (`deploy-orin-multimodal.yml`)

An Ansible playbook that deploys a FastAPI application on the Orin Nano. The app exposes REST endpoints (e.g., `/v1/...`) and reports health status including `voice_loaded` checks. This layer coordinates the two-hop pipeline: it sends text to Kokoro for base synthesis, then forwards the WAV to RVC for voice conversion.

---

## How It Is Deployed & Wired Together

### Deployment Flow

1. **Ansible playbook** (`deploy-orin-multimodal.yml`) provisions the Orin Nano: installs Python dependencies, copies model weights, writes the systemd unit file, and starts `raphael-tts.service`.
2. The Z170N's `raphael-rvc.service` is managed separately but wired into the same pipeline by endpoint URL.
3. The FastAPI app on the Orin acts as the orchestrator — it is the single entry point for voice requests.

### Data Flow (Two-Hop Pipeline)

1. **Request arrives** at the FastAPI layer on `orin-nano`.
2. **Hop 1:** Text is sent to Kokoro-82M on `orin-nano:8880` → returns 24 kHz mono WAV.
3. **Hop 2:** WAV is forwarded to RVC v2 on `z170n:8890` → returns converted 40 kHz WAV in the target voice.
4. **Response** is returned to the caller.

### Key Ports

| Service | Port | Protocol |
|---|---|---|
| Kokoro TTS (`orin-nano`) | `8880` | HTTP |
| RVC v2 (`z170n`) | `8890` | HTTP |

### Systemd Units

- `raphael-tts.service` — Kokoro-82M inference server on `orin-nano`
- `raphael-rvc.service` — RVC v2 conversion server on `z170n`

### Recent Changes (from Git)

- **Harness refactor:** The tool harness now uses a 4-phase state machine (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`), ensuring voice pipeline calls are validated before execution.
- **Tool safety invariant:** Synced with `harness_policy.MUTATING_TOOLS` to prevent accidental model file overwrites.
- **Watchdog hardening:** 2-stage stall abort and ticket dedup prevent hung voice synthesis jobs from blocking the pipeline.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech | The core capability — converts written text into spoken audio locally, no cloud needed. |
| **STT** | Speech-to-Text | The complementary pipeline (Whisper-based) that converts audio back to text; referenced in the broader multimodal stack. |
| **RVC** | Retrieval-based Voice Conversion | The model that transforms generic TTS output into a specific target voice using a trained index. |
| **IVF** | Inverted File (index) | Data structure used by RVC to quickly find the closest voice embeddings; `IVF298` = 298 centroids. |
| **WAV** | Waveform Audio File Format | The uncompressed audio container used between pipeline hops. |
| **VRAM** | Video Random-Access Memory | GPU memory; RVC and llama-server share ~10.5 GiB of the Z170N's 11 GiB VRAM. |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform; both TTS and RVC run on CUDA for acceleration. |
| **IaC** | Infrastructure as Code | The Ansible playbooks that declaratively deploy and configure the voice services. |
| **MiB** | Mebibyte | Binary unit of memory (1 MiB = 1,048,576 bytes); used to measure VRAM usage. |
| **kHz** | Kilohertz | Audio sample rate; Kokoro outputs 24 kHz, RVC outputs 40 kHz for higher fidelity. |
| **GPU** | Graphics Processing Unit | The hardware accelerator running neural inference for both synthesis and conversion. |
| **REST** | Representational State Transfer | The API style used by the FastAPI orchestration layer for HTTP-based communication. |
| **AST** | Abstract Syntax Tree | Referenced in the wiki planner; not directly part of voice but used in repo-mapping tools that may trigger voice notifications. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 09:37 AM EST.*
