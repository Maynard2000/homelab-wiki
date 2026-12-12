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
- **Deployment:** Configured via Ansible playbook `homelab-iac/playbooks/deploy-orin-multimodal.yml`, which also verifies voice model presence on disk (`voice_loaded` check) and exposes a `/v1` health endpoint.

### Hop 2 — Neural Voice Conversion (`z170n:8890`)

- **Service:** `raphael-rvc.service` (systemd)
- **Model:** Custom RVC v2 — `great_sage_en.pth` + `great_sage_en.index`
- **Training:** IVF298 index, 40 kHz, 400 epochs on 68 verified Mallorie Rodak English dub clips
- **Parameters:** `F0_UP_KEY` (pitch shift, value redacted)
- **Runtime:** CUDA GPU (`cuda:0`, `is_half=True`, CUDA graph capture disabled)
- **VRAM co-residency:** Shares GPU with `llama-server.service` (`--ctx-size 8192`) at ~10,485 / 11,264 MiB VRAM (~0.4 GiB headroom)

---

## How It Is Wired Together

### Ports & Endpoints

| Service | Host | Port |
|---------|------|------|
| Kokoro TTS | `orin-nano` (`192.168.1.200`) | `8880` |
| RVC v2 | `z170n` (`192.168.1.100`) | `8890` |

### Data Flow

1. **Dashboard** requests speech → fetches opener from `/static/openers/` (0 ms).
2. **Dashboard** simultaneously sends text to `orin-nano:8880` for Kokoro synthesis.
3. Kokoro returns a 24 kHz WAV blob (~1.7 s).
4. Dashboard forwards that WAV to `z170n:8890` for RVC voice conversion.
5. RVC returns the converted audio; dashboard plays opener → body sequentially.

### Deployment & IaC

- **Orin Nano TTS** is deployed via the Ansible playbook `deploy-orin-multimodal.yml`, which installs the Kokoro model, configures `raphael-tts.service`, and validates voice file existence at startup.
- **RVC on z170n** runs as `raphael-rvc.service`, co-located with `llama-server.service` on the same GPU. CUDA graph capture is disabled to avoid VRAM contention.
- **Whisper word-end trimming** is used upstream to align STT output before feeding text into the TTS pipeline.

### Recent Changes (from Git)

- **Harness refactor:** The tool harness now uses a 4-phase state machine (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`), ensuring voice-triggered tool calls pass through safety validation.
- **TOOL SAFETY INVARIANT** synced with `harness_policy.MUTATING_TOOLS` to prevent unsafe mutations during voice-initiated actions.
- **Watchdog hardening:** 2-stage stall abort and ticket dedup prevent hung voice synthesis from blocking the pipeline.
- **RAG sync:** `sync_rag` now includes OtterWiki and sends deleted document paths during incremental sync, keeping voice knowledge current.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | Converts written text into spoken audio — the core function of Hop 1 (Kokoro). |
| **STT** | Speech-to-Text | Converts spoken audio into text (Whisper); feeds the pipeline upstream. |
| **RVC** | Retrieval-based Voice Conversion | Neural model that transforms one voice into another (Hop 2 on z170n). |
| **WAV** | Waveform Audio File Format | Uncompressed audio container; Kokoro outputs 24 kHz mono WAV. |
| **IVF** | Inverted File (index) | RVC's search index structure (`IVF298`) for efficient voice feature matching. |
| **VRAM** | Video RAM | GPU memory; RVC and llama-server share ~10.5 GiB of 11 GiB available. |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform used by both RVC and llama-server. |
| **IaC** | Infrastructure as Code | Ansible playbooks (`deploy-orin-multimodal.yml`) automate service deployment. |
| **RAG** | Retrieval-Augmented Generation | Knowledge sync (`sync_rag`) keeps voice-triggered responses grounded in current docs. |
| **AST** | Abstract Syntax Tree | Used by the repo mapper; relevant when voice commands trigger code-aware tools. |
| **MoE** | Mixture of Experts | Architecture pattern in some LLMs; relevant to VRAM budgeting on z170n. |
| **OOM** | Out of Memory | Critical risk on z170n where RVC + llama-server nearly exhaust VRAM. |
| **TTL** | Time to Live | Cache expiry for synthesized audio blobs; prevents stale voice clips. |
| **KV-cache** | Key-Value Cache | LLM inference cache (`--ctx-size 8192`); competes with RVC for VRAM. |
| **PX** | Pitch (e.g., `F0_UP_KEY`) | RVC parameter controlling pitch shift of the converted voice. |
| **CAD** | Computer-Aided Design | Not used here — listed to clarify it does NOT appear in this service. |

**Key takeaway:** The voice pipeline is a latency-optimized, multi-hop chain. Each hop trades off quality vs. speed, and the tight VRAM budget on `z170n` means careful resource co-scheduling is essential to avoid

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 10:19 PM EST.*
