# Voice Optimization Playbooks

## Overview

The homelab's voice pipeline is a multi-hop, latency-optimized chain that converts text into a natural-sounding spoken response. Rather than a single monolithic service, the architecture splits work across three machines — each handling one stage of the pipeline — orchestrated by Ansible playbooks and kept alive by dedicated systemd units.

## Pipeline Architecture at a Glance

| Node | Role | Key Port |
|------|------|----------|
| `orin-nano` (`192.168.1.50`) | Base prosody synthesis (TTS) | 8880 |
| `z170n` (`192.168.1.100`) | Neural voice conversion (RVC) | 8890 |
| `pi4-worker-01` (`192.168.1.60`) | Web API / orchestration | 5000 |

> **Note:** The existing wiki page previously listed Kokoro on port 8080/8443 and a separate Web API on port 5000. Canonical sources confirm Kokoro now runs on **port 8880** on `orin-nano`, and a second hop — **RVC voice conversion on port 8890** on `z170n` — has been added. The stale port references (8080, 8443) and the standalone "Web API" description are **pruned** as outdated.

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
- **Runtime:** CUDA GPU (`cuda:0`, `is_half=True`, CUDA graph capture disabled).
- **Co-residency:** Shares GPU with `llama-server.service` (`--ctx-size 8192`) at ~10,485 / 11,264 MiB VRAM (~0.4 GiB headroom).
- **Host:** `z170n` (`192.168.1.100`), port **8890**.
- **Systemd unit:** `raphael-rvc.service`.

### Orchestration Layer

The orchestration layer on `pi4-worker-01` (`192.168.1.60`) coordinates the pipeline:

- **Opener playback:** Pre-recorded openers served from `/static/openers/` at 0 ms latency, followed by a 380 ms cadence pause.
- **Body synthesis:** The spoken body is capped to the first 2 declarative sentences (up to 260 characters) and fetched in parallel while the opener plays.
- **Whisper trimming:** Whisper `word_end` trimming is applied to align spoken output timing.

## Deployment & Wiring

### Ansible Playbooks

The primary deployment vehicle is `homelab-iac/playbooks/deploy-orin-multimodal.yml`. This playbook:

1. Installs Kokoro-82M dependencies on `orin-nano`.
2. Verifies voice model files exist on disk (health check returns `{"status": "ok", "voice_loaded": true}`).
3. Exposes the TTS API at `/v1` on port 8880.

### Systemd Units

| Unit Name | Host | Purpose |
|-----------|------|---------|
| `raphael-tts.service` | `orin-nano` (`192.168.1.50`) | Kokoro TTS engine |
| `raphael-rvc.service` | `z170n` (`192.168.1.100`) | RVC voice conversion |

### Data Flow

1. **Input text** arrives at the orchestration layer on `pi4-worker-01`.
2. Text is split: opener plays instantly from cache; body text (≤260 chars) is sent to `orin-nano:8880`.
3. Kokoro synthesizes a 24 kHz mono WAV with base prosody.
4. The WAV is forwarded to `z170n:8890` for RVC voice conversion, which applies the custom voice model.
5. The final converted audio is returned to the orchestration layer for delivery.

### Recent Changes (from Git)

- **Tool safety invariant sync:** The harness policy's `MUTATING_TOOLS` list is now synchronized with the tool safety invariant prompt, ensuring voice-triggered actions respect mutation boundaries.
- **Watchdog hardening:** 2-stage stall abort logic, ticket deduplication, max-seq IDs, and secret redaction have been added to prevent runaway voice sessions.
- **Harness refactor:** A 4-phase state machine (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`) now governs how voice commands are processed, reducing hallucinated tool calls.
- **RAG sync updates:** `sync_rag` now includes OtterWiki and sends deleted document paths during incremental sync, keeping voice knowledge current.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | The core capability — converts written text into spoken audio. Kokoro-82M handles this in Hop 1. |
| **RVC** | Retrieval-based Voice Conversion | A neural model that transforms one voice's timbre onto another. Used in Hop 2 to apply the custom character voice. |
| **IVF** | Inverted File Index | The indexing structure used by RVC (`IVF298`) to efficiently search the voice embedding space during conversion. |
| **WAV** | Waveform Audio File Format | The uncompressed audio container format used between pipeline hops (24 kHz mono). |
| **VRAM** | Video Random-Access Memory | GPU memory. Critical constraint — RVC and llama-server share ~10.5 GiB of 11 GiB VRAM on `z170n`. |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform. RVC runs on `cuda:0` with half-precision (`is_half=True`). |
| **STT** | Speech-to-Text | The inverse of TTS — converting spoken audio back to text. Whisper handles this in the homelab. |
| **IaC** | Infrastructure as Code | The Ansible playbooks that deploy and configure voice services are the homelab's IaC layer. |
| **KV-cache** | Key-Value Cache | GPU memory used by llama-server to store attention keys/values. Its `--ctx-size 8192` setting competes with RVC for VRAM. |
| **OOM** | Out of Memory | A failure state where VRAM is exhausted. The ~0.4 GiB headroom on `z170n` is tight — OOM risk exists if context grows. |
| **RAG** | Retrieval-Augmented Generation | The system that keeps voice responses grounded in current wiki/knowledge data via `sync_rag`. |
| **AST** | Abstract Syntax Tree |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 01:31 PM EST.*
