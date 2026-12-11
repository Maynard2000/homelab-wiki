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
- **Parameters:** `F0_UP_KEY` (pitch shift, redacted)
- **Runtime:** CUDA GPU (`cuda:0`, `is_half=True`, CUDA graph capture disabled)
- **Co-residency:** Shares GPU with `llama-server.service` (`--ctx-size 8192`) at ~10,485 / 11,264 MiB VRAM (~0.4 GiB headroom)

---

## How It Is Deployed & Wired Together

### Deployment

The Orin Nano's multimodal stack (including TTS) is provisioned via the Ansible playbook `homelab-iac/playbooks/deploy-orin-multimodal.yml`. This playbook deploys the Kokoro-82M model, configures the voice path, and registers `raphael-tts.service` as a systemd unit. The RVC v2 conversion service on `z170n` is similarly managed as `raphael-rvc.service`.

### Data Flow

1. **Dashboard** triggers speech generation, sending text to the pipeline.
2. **Hop 0:** The browser immediately plays a pre-recorded opener from `/static/openers/` (0 ms).
3. **Hop 1:** In parallel, the text is sent to `orin-nano:8880`. Kokoro-82M synthesizes a 24 kHz mono WAV with base prosody (~1.7 s).
4. **Hop 2:** The WAV is forwarded to `z170n:8890`. RVC v2 applies the custom voice model (`great_sage_en`) to transform the timbre, outputting 40 kHz audio.
5. **Playback:** The dashboard receives the final converted audio blob and plays it after the opener + cadence pause, producing a seamless two-part utterance.

### Port Summary

| Service | Host | Port |
|---------|------|------|
| Kokoro-82M TTS | `orin-nano` | 8880 |
| RVC v2 Conversion | `z170n` | 8890 |

### GPU Co-Residency on `z170n`

The RVC v2 service and `llama-server.service` (LLM inference) share a single GPU. Combined VRAM usage is ~10,485 MiB out of 11,264 MiB available, leaving only ~0.4 GiB headroom. CUDA graph capture is disabled on the RVC service to avoid additional memory pressure. This tight budget means any additional model loaded on this GPU risks an **OOM** (Out of Memory) crash.

### Recent Changes

Recent commits have focused on **harness hardening** (2-stage stall abort, ticket dedup, secret redaction) and **RAG sync improvements** (incremental sync sending deleted document paths, OtterWiki inclusion in `sync_rag`). A 4-phase state machine (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`) was extracted into the harness, improving reliability of automated tool execution that may interact with voice services.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | The core capability — converts written text into spoken audio across the pipeline. |
| **STT** | Speech-to-Text | The inverse of TTS; referenced in the broader voice service family (Whisper-based). |
| **RVC** | Retrieval-based Voice Conversion | A neural model that transforms one voice's timbre into another while preserving prosody. Used in Hop 2. |
| **IVF** | Inverted File (index) | The search structure inside RVC's `.index` file; IVF298 means 298 centroids for fast feature retrieval during conversion. |
| **VRAM** | Video RAM | Memory on the GPU; the tight 10,485/11,264 MiB budget on `z170n` limits what can co-reside. |
| **OOM** | Out of Memory | A crash condition when VRAM or system RAM is exhausted — a real risk given the 0.4 GiB headroom. |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform; both RVC and llama-server use `cuda:0`. |
| **WAV** | Waveform Audio File Format | The uncompressed audio container used for intermediate TTS output (24 kHz mono). |
| **IaC** | Infrastructure as Code | The Ansible playbook approach (`deploy-orin-multimodal.yml`) that provisions the TTS stack reproducibly. |
| **RAG** | Retrieval-Augmented Generation | The knowledge-retrieval system whose sync (`sync_rag`) was recently updated; voice service docs are indexed here. |
| **systemd** | System Daemon | Linux service manager; both `raphael-tts.service` and `raphael-rvc.service` are managed as systemd units. |
| **Cadence pause** | — | The deliberate 380 ms silence between opener and body speech, creating natural-sounding phrasing. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 10:52 AM EST.*
