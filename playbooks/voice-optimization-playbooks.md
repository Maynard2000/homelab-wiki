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
- **VRAM co-residency:** Runs alongside `llama-server.service` (`--ctx-size 8192`) at ~10,485 / 11,264 MiB VRAM (~0.4 GB headroom).
- **Host:** `z170n` (`192.168.1.100`), port **8890**.
- **Systemd unit:** `raphael-rvc.service`.

### Orchestration Layer

- **Host:** `pi4-worker-01` (`192.168.1.60`), port **5000**.
- **Role:** Receives text payloads, fans out to Hop 1 and Hop 2 in sequence, and returns the final audio stream.
- **Playbook:** Deployed via the `deploy-orin-multimodal.yml` playbook family; the orchestration logic lives in the lab-runner tooling.

## Data Flow & Latency Budget

The pipeline is designed for conversational responsiveness. Here is how the stages chain together:

1. **Opener playback:** Pre-recorded openers are served from `/static/openers/` at **0 ms** latency, followed by a **380 ms** cadence pause.
2. **Body text capping:** The spoken body is capped to the first 2 declarative sentences (up to **260 characters**) and fetched in parallel while the opener plays.
3. **Hop 1 (TTS):** The capped text is sent to `orin-nano:8880`. Kokoro synthesizes a 24 kHz mono WAV in ~1.7 s.
4. **Hop 2 (RVC):** The raw TTS audio is forwarded to `z170n:8890` for neural voice conversion, transforming the generic Kokoro prosody into the custom "Great Sage" voice profile.
5. **Whisper `word_end` trimming:** Post-processing trims silence at word boundaries to tighten the output.

## Deployment & Wiring

### Ansible Playbooks

The primary deployment vehicle is `homelab-iac/playbooks/deploy-orin-multimodal.yml`. This playbook:

- Installs Kokoro dependencies on `orin-nano`.
- Verifies voice model files exist on disk (health check endpoint returns `{"status": "ok", "voice_loaded": true}`).
- Exposes a `/v1` API endpoint for synthesis requests.

### Systemd Units

| Unit | Host | Purpose |
|------|------|---------|
| `raphael-tts.service` | `orin-nano` | Kokoro TTS engine |
| `raphael-rvc.service` | `z170n` | RVC voice conversion |

Both units are configured to restart on failure and are monitored by the homelab watchdog system.

### RAG Sync Integration

Recent commits show the voice pipeline's documentation and model references are kept in sync with the RAG (Retrieval-Augmented Generation) knowledge base:

- `sync_rag` now includes OtterWiki content and syncs Qdrant on every commit.
- Deleted document paths are sent during incremental sync to prevent stale voice pipeline references.

## Recent Changes

| Commit | Summary |
|--------|---------|
| `dac8ccd` | 2-stage stall abort, ticket dedup, max-seq IDs, secret redaction |
| `3b90bcc` | Refactored harness to 4-phase state machine (PLAN→VALIDATE→EXECUTE→UPDATE_STATE) |
| `dfe0085` | Send deleted document paths during incremental `sync_rag` |
| `aafa184` | Include OtterWiki in `sync_rag` and sync Qdrant on every commit |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | The core capability — converts written text into audible speech. Kokoro-82M handles this on `orin-nano`. |
| **STT** | Speech-to-Text | The inverse of TTS; captures user voice input and transcribes it. Uses faster-whisper in the homelab. |
| **RVC** | Retrieval-based Voice Conversion | A neural model that transforms one voice's timbre onto another's prosody. Here it converts Kokoro's generic output into the custom "Great Sage" voice. |
| **RAG** | Retrieval-Augmented Generation | Ensures the voice pipeline's documentation and model references stay current by syncing with Qdrant vector DB on every commit. |
| **IVF** | Inverted File Index | The indexing structure used in the RVC model (`IVF298`) for efficient audio feature retrieval during voice conversion. |
| **WAV** | Waveform Audio File Format | The uncompressed audio container used for TTS output (24 kHz mono). |
| **VRAM** | Video Random-Access Memory | GPU memory. Critical constraint here — RVC and llama-server share ~10.5 GB of 11 GB VRAM on `z170n`. |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform. RVC runs on `cuda:0` with half-precision (`is_half=True`) to save VRAM. |
| **IaC** | Infrastructure as Code | The Ansible play

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 10:25 PM EST.*
