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

The Orin Nano runs a lightweight HTTP API (deployed via the `deploy-orin-multimodal.yml` Ansible playbook) that accepts text and returns synthesized audio. The service checks for voice model availability at startup (`voice_loaded` health check) and exposes a `/v1/...` endpoint for synthesis requests.

### Hop 2 — Neural Voice Conversion (`z170n:8890`)

- **Service:** `raphael-rvc.service` (systemd)
- **Model:** Custom RVC v2 — `great_sage_en.pth` + `great_sage_en.index`
- **Index:** IVF298, 40 kHz, trained for 400 epochs on 68 verified Mallorie Rodak English dub clips
- **Parameters:** `F0_UP_KEY` (pitch shift, value redacted)
- **Runtime:** CUDA GPU (`cuda:0`, `is_half=True`, CUDA graph capture disabled)

The RVC service co-resides on the same GPU as `llama-server.service` (configured with `--ctx-size 8192`). Combined VRAM usage is approximately **10,485 / 11,264 MiB** (~0.4 GiB headroom), meaning both services share the GPU with tight memory budgeting.

---

## How It Is Wired Together

### Deployment

| Mechanism | Detail |
|-----------|--------|
| Orin Nano deploy | `homelab-iac/playbooks/deploy-orin-multimodal.yml` |
| systemd units | `raphael-tts.service`, `raphael-rvc.service` |
| Model files | `.pth` weights + `.index` on `z170n` |

### Data Flow

1. Dashboard triggers speech → fetches opener from `/static/openers/` (0 ms).
2. In parallel, dashboard sends text to `orin-nano:8880` for Kokoro-82M synthesis.
3. Kokoro returns 24 kHz WAV (~1.7 s).
4. Dashboard forwards the WAV blob to `z170n:8890` for RVC v2 voice conversion.
5. RVC returns the converted audio (40 kHz) → browser plays it after the opener + 380 ms pause.

### Port Summary

| Service | Port |
|---------|------|
| Kokoro TTS (`orin-nano`) | `8880` |
| RVC v2 (`z170n`) | `8890` |

---

## Recent Changes (Git Log)

Recent commits have focused on **harness hardening** and **RAG sync improvements** rather than pipeline architecture changes:

- **4-phase state machine** extracted in the harness (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`).
- **2-stage stall abort** and ticket deduplication for watchdog reliability.
- **Incremental `sync_rag`** now sends deleted document paths and includes OtterWiki, syncing Qdrant on every commit.
- **Tool safety invariant** synced with `harness_policy.MUTATING_TOOLS`.

These changes improve the reliability of the automation layer that *triggers* voice responses but do not alter the three-hop audio pipeline itself.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | Converts written text into spoken audio — the core function of Hop 1 (Kokoro-82M). |
| **STT** | Speech-to-Text | The inverse of TTS; used elsewhere in the homelab (Whisper) to transcribe user voice input before it reaches the LLM. |
| **RVC** | Retrieval-based Voice Conversion | A neural model that transforms one voice's timbre into another while preserving prosody — Hop 2 of the pipeline. |
| **IVF** | Inverted File (index) | The search structure inside RVC's `.index` file; IVF298 means 298 Voronoi cells used to find the closest voice embedding during conversion. |
| **VRAM** | Video RAM | Memory on the GPU; the tight 10,485/11,264 MiB budget means RVC and llama-server must coexist carefully. |
| **WAV** | Waveform Audio File Format | Uncompressed audio container; Kokoro outputs 24 kHz mono WAV before RVC upsamples to 40 kHz. |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform; both RVC and llama-server use `cuda:0` for inference. |
| **IaC** | Infrastructure as Code | The Ansible playbook (`deploy-orin-multimodal.yml`) that provisions the Orin Nano TTS service declaratively. |
| **RAG** | Retrieval-Augmented Generation | The system that keeps vector databases (Qdrant) in sync with wiki content so the LLM can ground answers in current docs. |
| **systemd** | System and Service Manager | Linux init system that manages `raphael-tts.service` and `raphael-rvc.service` — ensures they start on boot and restart on failure. |
| **KV-cache** | Key-Value Cache | GPU memory used by transformer attention layers; `llama-server`'s `--ctx-size 8192` determines how much KV-cache is pre-allocated, competing with RVC for VRAM. |
| **MoE** | Mixture of Experts | An architecture where only a subset of model parameters activate per token; relevant if the homelab adopts MoE LLMs that change VRAM profiles. |
| **OOM** | Out of Memory | A fatal condition when VRAM or RAM is exhausted; the ~0.4 GiB headroom on `z170n` makes OOM a real risk if

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 02:41 PM EST.*
