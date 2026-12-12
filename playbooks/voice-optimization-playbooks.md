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
- **Runtime:** CUDA GPU (`cuda:0`, `is_half=True`, CUDA graph capture disabled), co-resident with `llama-server.service` (`--ctx-size 8192`) at ~10,485 / 11,264 MiB VRAM (~0.4 GB headroom).
- **Host:** `z170n` (`192.168.1.100`), port **8890**.
- **Systemd unit:** `raphael-rvc.service`.
- **Parameters:** `F0_UP_KEY` (pitch shift key, value redacted for security).

### Orchestration Layer

- **Host:** `pi4-worker-01` (`192.168.1.60`), port **5000**.
- **Role:** Web API that receives text payloads, dispatches them to the TTS and RVC hops in sequence, and returns the final audio stream.
- **Playbook:** Deployed via the multimodal playbook suite; the orchestration layer is wired to call `orin-nano:8880` first, then pipe the resulting WAV to `z170n:8890` for voice conversion.

## Latency Optimization Strategy

The pipeline is tuned for conversational responsiveness:

- **Opener playback:** Pre-recorded openers are served from `/static/openers/` at **0 ms** latency, followed by a **380 ms** cadence pause.
- **Body synthesis:** The spoken body is capped to the first **2 declarative sentences** (up to **260 characters**) and fetched in parallel while the opener plays.
- **Whisper trimming:** Word-end trimming via Whisper STT ensures clean audio boundaries.
- **VRAM co-residency:** RVC shares GPU memory with `llama-server` on `z170n`, requiring careful VRAM budgeting (~0.4 GB headroom).

## Deployment & Wiring

### Ansible Playbooks

The primary deployment playbook is `homelab-iac/playbooks/deploy-orin-multimodal.yml`. It:

1. Installs Kokoro-82M dependencies on `orin-nano`.
2. Verifies voice model files exist on disk (health check: `voice_loaded`).
3. Exposes the TTS API at `/v1` on port 8880.
4. Configures `raphael-tts.service` as a systemd unit for automatic restart on failure.

### Systemd Units

| Unit | Host | Purpose |
|------|------|---------|
| `raphael-tts.service` | `orin-nano` | Kokoro TTS engine |
| `raphael-rvc.service` | `z170n` | RVC voice conversion |

### Data Flow

1. **Input:** Text payload arrives at the orchestration API (`pi4-worker-01:5000`).
2. **Hop 1:** Orchestration sends text to `orin-nano:8880` → Kokoro synthesizes 24 kHz mono WAV.
3. **Hop 2:** WAV is forwarded to `z170n:8890` → RVC converts timbre to the custom voice profile.
4. **Output:** Final converted audio is returned to the caller.

### Recent Changes (from Git)

- **Tool safety invariant sync:** `TOOL SAFETY INVARIANT` now synced with `harness_policy.MUTATING_TOOLS` to prevent accidental state mutations.
- **Watchdog hardening:** 2-stage stall abort, ticket dedup, max-seq IDs, and secret redaction added.
- **Harness refactor:** 4-phase state machine (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`) extracted for clarity.
- **RAG sync:** `sync_rag` now includes OtterWiki and sends deleted document paths during incremental sync; Qdrant synced on every commit.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| TTS | Text-to-Speech | Converts written text into spoken audio — the core function of Hop 1 (Kokoro). |
| STT | Speech-to-Text | Converts spoken audio back to text — used for word-end trimming and input capture. |
| RVC | Retrieval-based Voice Conversion | Neural model that transforms one voice's timbre into another — Hop 2's job. |
| WAV | Waveform Audio File Format | Uncompressed audio container; the intermediate format between TTS and RVC hops. |
| IVF | Inverted File Index | Indexing structure used by RVC to speed up feature retrieval during conversion. |
| VRAM | Video RAM | GPU memory; RVC and llama-server share it on `z170n`, requiring tight budgeting. |
| CUDA | Compute Unified Device Architecture | NVIDIA's GPU computing platform; required for RVC inference acceleration. |
| API | Application Programming Interface | The HTTP endpoints (`/v1`, port 5000) that allow services to communicate. |
| IaC | Infrastructure as Code | Ansible playbooks that declaratively deploy and configure all voice services. |
| RAG | Retrieval-Augmented Generation | Knowledge retrieval system synced with voice pipeline docs via `sync_rag`. |
| systemd | System and Service Manager | Linux init system that keeps `raphael-tts` and `raphael-rvc` running persistently. |
| KV-cache | Key-Value Cache |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 02:10 AM EST.*
