# Voice Optimization Service

## Overview

The Voice Optimization Service delivers a **multi-hop speech synthesis pipeline** across the homelab. Rather than a single monolithic TTS server, audio passes through three distinct stages: an **opener** served instantly from pre-recorded static files, a **base prosody synthesis** hop on a Jetson Orin Nano using **Kokoro-82M**, and a **neural voice conversion** hop on a separate workstation using **RVC v2** to transform the output into a custom target voice. The front-end dashboard orchestrates playback by fetching synthesized audio blobs and playing them sequentially in the browser.

> **Note:** Earlier wiki revisions listed components (RabbitMQ, Kafka, Kubernetes, Jenkins, etc.) that do not appear in any canonical git files for this service. Those entries have been **removed** as stale.

---

## Installed & Configured Components

| Node | Role |
|------|------|
| `orin-nano` (Jetson Orin Nano) | Base TTS synthesis (Kokoro-82M) |
| `z170n` (Workstation) | Neural voice conversion (RVC v2) |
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

### Hop 2 — Neural Voice Conversion (`z170n:8890`)

- **Service:** `raphael-rvc.service` (systemd)
- **Model:** Custom RVC v2 checkpoint `great_sage_en.pth` + `great_sage_en.index`
- **Index:** IVF298 (298 centroids), 40 kHz output
- **Training:** 400 epochs on 68 verified Mallorie Rodak English dub clips
- **Runtime:** CUDA GPU (`cuda:0`, `is_half=True`, CUDA graph capture disabled)
- **Co-residency:** Shares GPU with `llama-server.service` (`--ctx-size 8192`) at ~10,485 / 11,264 MiB VRAM (~0.4 GiB headroom)

---

## Data Flow & Wiring

```
Dashboard Request
  ├─► Hop 0: /static/openers/ (0 ms) ──► 380 ms pause
  ├─► Hop 1: POST orin-nano:8880 ──► Kokoro-82M WAV (24 kHz)
  └─► Hop 2: POST z170n:8890 ──► RVC v2 converted WAV (40 kHz)
                                    └─► Browser sequential playback
```

1. The dashboard fires a speech request.
2. The opener audio plays immediately from static files.
3. In parallel, the body text is sent to `orin-nano:8880` for Kokoro prosody synthesis.
4. The resulting WAV is forwarded to `z170n:8890` for RVC voice conversion.
5. The final converted audio is streamed back and queued for browser playback.

---

## Deployment & Infrastructure

### systemd Units

| Unit | Host | Purpose |
|------|------|---------|
| `raphael-tts.service` | `orin-nano` | Kokoro-82M TTS on port 8880 |
| `raphael-rvc.service` | `z170n` | RVC v2 voice conversion on port 8890 |

### Ansible Playbooks

- **`deploy-orin-multimodal.yml`** — Deploys the multimodal stack on the Jetson Orin Nano, including voice model loading and health-check endpoints (`/v1/health` returning `voice_loaded`).

### GPU Co-Residency on `z170n`

The RVC service shares a single GPU with `llama-server.service`. Total VRAM usage is ~10,485 MiB out of 11,264 MiB available, leaving roughly 0.4 GiB headroom. CUDA graph capture is explicitly disabled to avoid instability under shared memory pressure.

---

## Recent Changes (Git Log)

Recent commits have focused on **harness hardening** and **RAG sync improvements** rather than voice pipeline changes:

- **Tool safety invariant** synced with `harness_policy.MUTATING_TOOLS`
- **2-stage stall abort** and ticket deduplication in the watchdog
- **4-phase state machine** extracted (PLAN → VALIDATE → EXECUTE → UPDATE_STATE)
- **Incremental `sync_rag`** now sends deleted document paths and includes OtterWiki

No changes to the voice pipeline endpoints, models, or systemd units were introduced in this review cycle.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | Converts written text into spoken audio — the core function of Hop 1 (Kokoro-82M). |
| **STT** | Speech-to-Text | The inverse of TTS; referenced in the wiki planner alongside voice services. |
| **RVC** | Retrieval-based Voice Conversion | A neural model that transforms one voice's timbre into another while preserving prosody — used in Hop 2. |
| **IVF** | Inverted File Index | A vector search structure used in RVC's `.index` file to find the closest training embeddings during conversion. |
| **WAV** | Waveform Audio File Format | The uncompressed audio container used for intermediate pipeline outputs. |
| **VRAM** | Video RAM | GPU memory; critically constrained on `z170n` where RVC and llama-server co-reside. |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform; RVC runs on `cuda:0` with half-precision (`is_half=True`). |
| **systemd** | System and Service Manager | Linux init system that manages `raphael-tts.service` and `raphael-rvc.service` as persistent daemons. |
| **IaC** | Infrastructure as Code | The Ansible playbooks (e.g., `deploy-orin-multimodal.yml`) that declaratively provision voice services. |
| **RAG** | Retrieval-Augmented Generation | The knowledge-retrieval system synced alongside voice services; ensures wiki content stays current. |
| **KV-cache** | Key-Value Cache | GPU memory used by llama-server to store attention keys/values; competes with RVC for VRAM on `z170n`. |
| **MoE** | Mixture of Experts | A model architecture pattern; not used in the voice pipeline but relevant to the broader homelab LLM stack. |
| **AST** | Abstract Syntax Tree | Referenced in the wiki planner for code-mapping tools; not directly part of voice synthesis. |
| **TTL** | Time to Live | How long cached data remains valid; relevant to opener caching and RAG sync freshness. |
| **OOM** | Out of Memory | A critical failure mode when VRAM is exhausted; the ~0.4 GiB headroom on `z170n` is monitored to prevent OOM kills. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 07:07 AM EST.*
