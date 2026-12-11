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
- **Parameters:** `F0_UP_KEY` (pitch shift key, value redacted in canonical sources).

### Orchestration Layer

The orchestration layer on `pi4-worker-01` (`192.168.1.60`) coordinates the pipeline:

- **Opener playback:** Pre-recorded openers served from `/static/openers/` at 0 ms latency, followed by a 380 ms cadence pause.
- **Body text capping:** The spoken body is capped to the first 2 declarative sentences (up to 260 characters) and fetched in parallel while the opener plays.
- **Whisper `word_end` trimming:** Used for precise timing alignment on the STT side.

## Deployment & Wiring

### Ansible Playbooks

| Playbook | Target | Purpose |
|----------|--------|---------|
| `deploy-orin-multimodal.yml` | `orin-nano` | Deploy TTS engine, verify voice model files |
| *(RVC deploy)* | `z170n` | Deploy RVC service + model checkpoint |

The `deploy-orin-multimodal.yml` playbook includes a health-check task that verifies the voice model file exists on disk (`os.path.exists(VOICE_PATH)`) and exposes a `/v1` endpoint for status reporting.

### Systemd Units

- **`raphael-tts.service`** on `orin-nano` — keeps Kokoro TTS alive on port 8880.
- **`raphael-rvc.service`** on `z170n` — keeps RVC voice conversion alive on port 8890.

### Data Flow

1. **Input text** arrives at the orchestration layer (`pi4-worker-01`).
2. **Opener** plays instantly from pre-cached static files (0 ms).
3. **Body text** (≤260 chars, 2 sentences) is sent to `orin-nano:8880` for Kokoro prosody synthesis → 24 kHz WAV.
4. The WAV is forwarded to `z170n:8890` for RVC neural voice conversion, applying the custom `great_sage_en` voice profile.
5. The final converted audio is returned to the caller.

### VRAM Co-Residency on `z170n`

The RVC service shares GPU memory with `llama-server.service` (the local LLM inference server). Combined usage is ~10,485 MiB out of 11,264 MiB available, leaving ~0.4 GiB headroom. CUDA graph capture is disabled to avoid additional VRAM spikes.

## Recent Changes (from Git)

Recent commits have focused on hardening and refactoring rather than voice pipeline changes:

- **Harness state machine:** Refactored into a 4-phase model (PLAN → VALIDATE → EXECUTE → UPDATE_STATE).
- **Watchdog hardening:** 2-stage stall abort, ticket dedup, max-seq IDs, and secret redaction.
- **RAG sync:** `sync_rag` now includes OtterWiki and sends deleted document paths during incremental sync.
- **Tool safety:** `TOOL SAFETY INVARIANT` synced with `harness_policy.MUTATING_TOOLS`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | The core capability — converting text to audible speech via Kokoro-82M |
| **STT** | Speech-to-Text | The inverse pipeline; Whisper handles STT with `word_end` trimming for timing |
| **RVC** | Retrieval-based Voice Conversion | Neural voice cloning/conversion that transforms Kokoro's output into a custom voice profile |
| **IVF** | Inverted File Index | The indexing structure in RVC (`IVF298`) used to find similar voice embeddings during conversion |
| **WAV** | Waveform Audio File Format | The uncompressed audio format used between pipeline hops (24 kHz mono) |
| **VRAM** | Video RAM | GPU memory; RVC and llama-server share ~10.5 GiB of 11 GiB on `z170n` |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform; RVC runs on `cuda:0` with half-precision |
| **KV-cache** | Key-Value Cache | GPU memory used by llama-server's context window (`--ctx-size 8192`); competes with RVC for VRAM |
| **IaC** | Infrastructure as Code | Ansible playbooks (`deploy-orin-multimodal.yml`) that automate deployment |
| **AST** | Abstract Syntax Tree | Used by the repo mapper tool for code analysis (referenced in wiki planner) |
| **RAG** | Retrieval-Augmented Generation | The knowledge retrieval system; `sync_rag` keeps vector

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 10:57 AM EST.*
