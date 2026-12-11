# Voice Optimization Playbooks

## Overview

The homelab's voice pipeline is a multi-hop, latency-optimized chain that converts text into a natural-sounding spoken response. Rather than a single monolithic service, the architecture splits work across three machines — each handling one stage of the pipeline — orchestrated by Ansible playbooks and kept alive by dedicated systemd units.

## Pipeline Architecture at a Glance

| Node | Role | Key Port |
|------|------|----------|
| `orin-nano` (`192.168.1.50`) | Base prosody synthesis (TTS) | 8880 |
| `z170n` (`192.168.1.100`) | Neural voice conversion (RVC) | 8890 |
| `pi4-worker-01` (`192.168.1.60`) | Web API / orchestration | 5000 |

> **Note:** The existing wiki page listed Kokoro on port 8080/8443 and a separate Web API on port 5000. Canonical sources confirm Kokoro now runs on **port 8880** on `orin-nano`, and a second hop — **RVC voice conversion on port 8890** on `z170n` — has been added. The stale port references (8080, 8443) and the standalone "Web API" description are **pruned** as outdated.

## Service Details

### Hop 1 — Base Prosody Synthesis (Kokoro TTS)

- **Engine:** Kokoro-82M, a lightweight neural text-to-speech model.
- **Voice profile:** `af_aoede` at `speed=0.94`.
- **Output:** 24 kHz mono WAV, ~1.7 s synthesis latency.
- **Host:** `orin-nano` (`192.168.1.50`), port **8880**.
- **Systemd unit:** `raphael-tts.service`.
- **Playbook:** `homelab-iac/playbooks/deploy-orin-multimodal.yml` — deploys the TTS engine and verifies voice model files are present on disk.

### Hop 2 — Neural Voice Conversion (RVC)

- **Model:** Custom RVC v2 checkpoint `great_sage_en.pth` + `great_sage_en.index` (IVF298, 40 kHz, 400 epochs trained on 68 verified Mallorie Rodak English dub clips).
- **Runtime:** CUDA GPU (`cuda:0`, `is_half=True`, CUDA graph capture disabled) co-resident with `llama-server.service` (`--ctx-size 8192`) at ~10,485 / 11,264 MiB VRAM (~0.4 GiB headroom).
- **Host:** `z170n` (`192.168.1.100`), port **8890**.
- **Systemd unit:** `raphael-rvc.service`.

### Hop 3 — Orchestration & Web API

- **Host:** `pi4-worker-01` (`192.168.1.60`), port **5000**.
- **Role:** Accepts text input, calls Hop 1 and Hop 2 in sequence, and returns the final audio stream.

## Data Flow & Latency Optimizations

The pipeline is designed for minimal perceived latency through several techniques:

1. **Opener pre-fetch:** A canned audio opener is served from `/static/openers/` at **0 ms** latency, followed by a **380 ms** cadence pause. This masks the time needed to synthesize the spoken body.
2. **Parallel body fetch:** The spoken body is capped to the first 2 declarative sentences (up to 260 characters) and fetched in parallel while the opener plays.
3. **Whisper `word_end` trimming:** Used on the STT side to trim trailing silence, reducing round-trip time in conversational loops.

## Deployment & Wiring

### Ansible Playbooks

The primary deployment playbook is `homelab-iac/playbooks/deploy-orin-multimodal.yml`. It:

- Installs Kokoro dependencies on `orin-nano`.
- Verifies voice model files exist on disk (health check returns `{"status": "ok", "voice_loaded": true}`).
- Exposes a `/v1` API endpoint on port 8880.

### Systemd Units

| Unit Name | Host | Purpose |
|-----------|------|---------|
| `raphael-tts.service` | `orin-nano` (`192.168.1.50`) | Kokoro TTS engine |
| `raphael-rvc.service` | `z170n` (`192.168.1.100`) | RVC voice conversion |

### VRAM Co-Residency on `z170n`

The RVC service shares GPU memory with `llama-server.service` (the local LLM inference server). Combined usage sits at ~10,485 MiB out of 11,264 MiB available, leaving ~0.4 GiB headroom. CUDA graph capture is explicitly disabled to avoid OOM (Out-Of-Memory) crashes under concurrent load.

### Recent Hardening (from Git commits)

- **2-stage stall abort** in the watchdog prevents hung voice synthesis from blocking the pipeline.
- **Ticket dedup and max-seq IDs** ensure that voice-related error tickets don't flood the ticketing system.
- **Secret redaction** strips sensitive parameters (e.g., `F0_UP_KEY`) from logs and wiki output.
- **4-phase state machine** (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`) in the harness ensures voice tool calls are validated before execution, preventing malformed requests from reaching the GPU.

## Pruning Notes

The following items from the previous wiki revision are **removed** as stale:

- ~~Kokoro on port 8080~~ → now port **8880**
- ~~Kokoro on port 8443~~ → no longer referenced
- ~~Standalone "Web API" on port 5000 as a separate service~~ → now described as orchestration layer on `pi4-worker-01`

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | The core capability — converts written text into audible speech via Kokoro-82M. |
| **STT** | Speech-to-Text | The inverse pipeline; Whisper handles STT with `word_end` trimming to reduce latency. |
| **RVC** | Retrieval-based Voice Conversion | Takes Kokoro's generic voice output and converts it to a custom target voice (the "Great Sage" persona). |
| **IVF** | Inverted File Index | The indexing structure inside the RVC model (`IVF298`) that speeds up feature retrieval during conversion. |
| **VRAM** | Video RAM | Dedicated GPU memory; tight budget on `z170n` forces careful co-residency management. |
| **OOM** | Out-Of-Memory | A crash condition when VRAM is exhausted; mitigated by disabling CUDA graph capture. |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform; RVC runs on `cuda:0` with half-precision (`is_half=True`). |
| **WAV** | Waveform Audio File Format | The output audio container — 24 kHz mono, uncompressed for minimal encoding latency. |
| **IaC** | Infrastructure as Code | Ansible playbooks define the entire voice stack declaratively, enabling reproducible deploys. |
| **KV-cache** | Key-Value Cache | GPU memory used by `llama-server` to store attention keys/values; competes with RVC for VRAM

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 02:46 PM EST.*
