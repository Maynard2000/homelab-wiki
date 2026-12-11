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
- **Deployment:** Configured via Ansible playbook `deploy-orin-multimodal.yml`, which also verifies voice model presence at runtime (`voice_loaded` health check)

### Hop 2 — Neural Voice Conversion (`z170n:8890`)

- **Service:** `raphael-rvc.service` (systemd)
- **Model:** Custom RVC v2 — `great_sage_en.pth` + `great_sage_en.index`
- **Training data:** 68 verified Mallorie Rodak English dub clips, 400 epochs, IVF298 index
- **Output sample rate:** 40 kHz
- **Runtime:** CUDA GPU (`cuda:0`, `is_half=True`, CUDA graph capture disabled)
- **VRAM co-residency:** Shares GPU with `llama-server.service` (`--ctx-size 8192`) at ~10,485 / 11,264 MiB VRAM (~0.4 GiB headroom)
- **Parameters:** `F0_UP_KEY` (pitch shift key, value redacted in canonical files)

---

## How It Is Wired Together

### Port Map

| Service | Host | Port |
|---------|------|------|
| Kokoro TTS | `orin-nano` (`192.168.1.200`) | 8880 |
| RVC v2 | `z170n` (`192.168.1.100`) | 8890 |

### Data Flow

1. **Dashboard** triggers speech generation, passing text to the pipeline.
2. **Opener** is fetched instantly from static files and played in the browser.
3. **Body text** is sent in parallel to `orin-nano:8880` for Kokoro prosody synthesis → 24 kHz WAV.
4. The WAV is forwarded to `z170n:8890` for RVC voice conversion → 40 kHz WAV in the target voice.
5. The final audio blob is returned to the dashboard and queued for sequential playback.

### Deployment & Infrastructure

- **Ansible playbooks** (`homelab-iac/playbooks/deploy-orin-multimodal.yml`) handle Orin Nano deployment, including health-check endpoints that confirm voice model availability.
- **Systemd units** (`raphael-tts.service`, `raphael-rvc.service`) manage process lifecycle on each node.
- **GPU co-residency** on `z170n` requires careful VRAM budgeting — RVC and `llama-server` together consume ~10.5 GiB of 11 GiB available, leaving minimal headroom. CUDA graph capture is disabled to avoid additional memory allocation.

### Recent Changes (from Git)

- **Harness refactor:** The tool harness was refactored into a 4-phase state machine (PLAN → VALIDATE → EXECUTE → UPDATE_STATE), improving reliability of voice-triggered tool calls.
- **RAG sync:** `sync_rag` now includes OtterWiki and sends deleted document paths during incremental syncs, keeping the knowledge base current.
- **Watchdog hardening:** 2-stage stall abort and ticket deduplication improve resilience when the voice pipeline stalls.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | Core function — converts text into spoken audio via Kokoro-82M |
| **STT** | Speech-to-Text | Complementary service (Faster-Whisper) that converts voice input back to text |
| **RVC** | Retrieval-based Voice Conversion | Neural model that transforms Kokoro's generic voice into the custom target voice |
| **IVF** | Inverted File Index | Index structure used by RVC for efficient voice feature retrieval (`IVF298`) |
| **WAV** | Waveform Audio File Format | Uncompressed audio container used for intermediate and final output |
| **VRAM** | Video RAM | GPU memory — critically constrained on `z170n` where RVC and llama-server co-reside |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform used for RVC inference |
| **F0** | Fundamental Frequency (pitch) | `F0_UP_KEY` shifts the pitch of converted voice output |
| **KV-cache** | Key-Value Cache | GPU memory structure used by llama-server; its `--ctx-size 8192` setting competes with RVC for VRAM |
| **MoE** | Mixture of Experts | Architecture pattern (not used here, but relevant to Kokoro's model design family) |
| **RAG** | Retrieval-Augmented Generation | Knowledge retrieval system synced with voice pipeline context |
| **IaC** | Infrastructure as Code | Ansible playbooks that deploy and configure the voice services reproducibly |
| **CADENCE PAUSE** | — | The 380 ms silence between opener and body speech, creating natural-sounding delivery rhythm |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 06:27 PM EST.*
