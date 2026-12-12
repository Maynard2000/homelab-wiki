# Voice Optimization Service

## Overview

The Voice Optimization Service delivers a **multi-hop speech synthesis pipeline** across the homelab. Rather than a single monolithic TTS server, audio passes through three distinct stages: an **opener** served instantly from pre-recorded static files, a **base prosody synthesis** hop on a Jetson Orin Nano using **Kokoro-82M**, and a **neural voice conversion** hop on a separate workstation using **RVC v2** to transform the output into a custom target voice. The front-end dashboard orchestrates playback by fetching synthesized audio blobs and playing them sequentially in the browser.

> **Note:** Earlier wiki revisions listed components (RabbitMQ, Kafka, Kubernetes, Jenkins, etc.) that do not appear in any canonical git files for this service. Those entries have been **removed** as stale.

---

## Installed & Configured Components

| Node | Role |
|------|------|
| `orin-nano` (`192.168.1.200`) | Base TTS synthesis (Kokoro-82M) |
| `z170n` (`192.168.1.100`) | Neural voice conversion (RVC v2) |
| Dashboard (browser) | Speech queue & sequential playback |

---

## The Three-Hop Voice Pipeline

### Hop 0 — Opener Playback (0 ms latency)

Pre-recorded audio openers are served from `/static/openers/` with **zero synthesis latency**. These are followed by a **380 ms cadence pause** before the body speech begins. The spoken body is capped to the **first 2 declarative sentences** (up to 260 characters) and is fetched **in parallel** while the opener plays, minimizing perceived delay.

### Hop 1 — Base Prosody Synthesis (`orin-nano:8880`)

- **Service:** `raphael-tts.service` (systemd)
- **Engine:** Kokoro-82M (82M parameters)
- **Voice profile:** `af_aoede`, `speed=0.94`
- **Output:** 24 kHz mono WAV
- **Latency:** ~1.7 s synthesis time
- **Deployment:** Configured via Ansible playbook `homelab-iac/playbooks/deploy-orin-multimodal.yml`, which also verifies voice model presence on disk (`voice_loaded` health check).

### Hop 2 — Neural Voice Conversion (`z170n:8890`)

- **Service:** `raphael-rvc.service` (systemd)
- **Model:** Custom RVC v2 — `great_sage_en.pth` + `great_sage_en.index`
- **Training:** IVF298 index, 40 kHz, 400 epochs on 68 verified Mallorie Rodak English dub clips
- **Runtime:** CUDA GPU (`cuda:0`, `is_half=True`, CUDA graph capture disabled)
- **VRAM co-residency:** Shares GPU with `llama-server.service` (`--ctx-size 8192`) at ~10,485 / 11,264 MiB VRAM (~0.4 GiB headroom)
- **Parameters:** `F0_UP_KEY` (pitch shift key, value redacted in canonical files)

---

## How It's Wired Together

### Data Flow

1. **Dashboard** triggers speech → fetches opener from `/static/openers/` (instant).
2. **In parallel**, the dashboard sends the body text to `orin-nano:8880` for Kokoro prosody synthesis.
3. The resulting 24 kHz WAV is forwarded to `z170n:8890` for RVC voice conversion to the target voice.
4. The converted audio blob is returned and queued for sequential browser playback after the opener finishes.

### Ports & Services

| Service | Host | Port |
|---------|------|------|
| `raphael-tts.service` | `orin-nano` (`192.168.1.200`) | 8880 |
| `raphael-rvc.service` | `z170n` (`192.168.1.100`) | 8890 |

### Deployment & IaC

- **Orin Nano multimodal stack** is deployed via the Ansible playbook `deploy-orin-multimodal.yml` in `homelab-iac/`. This playbook configures the Kokoro TTS service and includes a health-check endpoint that reports `status: "ok"` and `voice_loaded: true/false` based on whether the voice model file exists on disk.
- **RVC service** runs as a standalone systemd unit on `z170n`, co-located with the LLM inference server. The CUDA graph capture is explicitly disabled to avoid VRAM contention.

### Recent Hardening & Refactors

Recent commits have improved the broader harness that orchestrates this pipeline:

- **4-phase state machine** (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`) extracted in the harness for clearer execution flow.
- **2-stage stall abort** in the watchdog prevents hung voice synthesis from blocking the queue.
- **Ticket dedup and max-seq IDs** ensure that repeated synthesis failures don't flood the ticket system.
- **Secret redaction** prevents sensitive parameters (like `F0_UP_KEY`) from leaking into logs or wiki output.
- **RAG sync** now includes OtterWiki and sends deleted document paths during incremental sync, keeping the knowledge base current.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | Core function — converts text into spoken audio via Kokoro-82M |
| **STT** | Speech-to-Text | Complementary service (Faster-Whisper) for voice input |
| **RVC** | Retrieval-based Voice Conversion | Transforms base TTS output into a custom target voice |
| **IVF** | Inverted File (index) | The `IVF298` index structure used by RVC for efficient voice matching |
| **VRAM** | Video RAM | GPU memory — RVC and llama-server share ~10.5 GiB of 11 GiB |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU compute platform used for RVC inference |
| **IaC** | Infrastructure as Code | Ansible playbooks (`deploy-orin-multimodal.yml`) automate deployment |
| **WAV** | Waveform Audio File Format | Output format from Kokoro (24 kHz mono) |
| **F0** | Fundamental Frequency (pitch) | `F0_UP_KEY` controls pitch shifting during voice conversion |
| **LLM** | Large Language Model | `llama-server` co-resident on GPU, competing for VRAM |
| **RAG** | Retrieval-Augmented Generation | Knowledge sync ensures voice service docs stay current |
| **systemd** | System and Service Manager | Linux init system managing `raphael-tts` and `raphael-rvc` units |
| **MoE** | Mixture of Experts | Not used here, but relevant to Kokoro-82M's architecture family |
| **AST** | Abstract Syntax Tree | Used by repo mapper, not directly in voice pipeline |
| **KV-cache** | Key-Value Cache | GPU memory context cache for llama-server (`--ctx-size 8192`) |
| **OOM** | Out of Memory | Critical risk — only ~0.4 GiB VRAM headroom on `z170n` |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 02:05 AM EST.*
