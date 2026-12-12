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
- **Runtime:** CUDA GPU (`cuda:0`, `is_half=True`, CUDA graph capture disabled) co-resident with `llama-server.service` (`--ctx-size 8192`) at ~10,485 / 11,264 MiB VRAM (~0.4 GiB headroom).
- **Host:** `z170n` (`192.168.1.100`), port **8890**.
- **Systemd unit:** `raphael-rvc.service`.
- **Parameters:** `F0_UP_KEY` (pitch-shift key, value redacted for security).

### Orchestration Layer

The orchestration layer on `pi4-worker-01` (`192.168.1.60`) coordinates the pipeline:

1. **Opener playback:** Pre-recorded openers are served from `/static/openers/` at 0 ms latency, followed by a 380 ms cadence pause.
2. **Body synthesis:** The spoken body is capped to the first 2 declarative sentences (up to 260 characters) and fetched in parallel while the opener plays.
3. **Hop chaining:** Text is sent to Kokoro on `orin-nano:8880`, which returns a base prosody WAV. That WAV is then piped to RVC on `z170n:8890` for neural voice conversion, producing the final output.

## Deployment & Wiring

### Ansible Playbooks

| Playbook | Target | Purpose |
|----------|--------|---------|
| `deploy-orin-multimodal.yml` | `orin-nano` | Deploy Kokoro TTS, verify voice models |
| RVC deploy playbook | `z170n` | Deploy RVC v2 runtime + checkpoints |

### Systemd Units

- **`raphael-tts.service`** on `orin-nano` — keeps Kokoro alive on port 8880.
- **`raphael-rvc.service`** on `z170n` — keeps the RVC conversion server alive on port 8890.

### Data Flow

```
Text Input
  → pi4-worker-01 (orchestration, port 5000)
    → orin-nano:8880 (Kokoro TTS → base WAV)
      → z170n:8890 (RVC voice conversion → final WAV)
        → Audio output to user
```

### Recent Changes (from Git)

- **Harness refactor:** The execution harness was refactored into a 4-phase state machine (PLAN → VALIDATE → EXECUTE → UPDATE_STATE), improving reliability of multi-step tool calls including voice pipeline invocations.
- **Watchdog hardening:** 2-stage stall abort logic was added, preventing hung voice synthesis jobs from blocking the pipeline indefinitely.
- **RAG sync:** `sync_rag` now includes OtterWiki and syncs Qdrant on every commit, ensuring voice-related documentation stays current in the knowledge base.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| TTS | Text-to-Speech | Converts written text into audio; Kokoro handles this on `orin-nano` |
| RVC | Retrieval-based Voice Conversion | Neural model that transforms base TTS output into a target voice timbre |
| STT | Speech-to-Text | The inverse of TTS; used elsewhere in the homelab for voice input |
| IVF | Inverted File Index | Index structure used by RVC for efficient feature retrieval during conversion |
| CUDA | Compute Unified Device Architecture | NVIDIA's GPU computing platform; RVC runs on CUDA for real-time inference |
| VRAM | Video RAM | Memory on the GPU; RVC and llama-server share ~10.5 GiB of 11 GiB available |
| WAV | Waveform Audio File Format | The uncompressed audio format used between pipeline hops |
| MiB | Mebibyte (2²⁰ bytes) | Unit used to measure VRAM consumption on `z170n` |
| IaC | Infrastructure as Code | Ansible playbooks that declaratively deploy and configure voice services |
| F0 | Fundamental Frequency | Pitch of a voice signal; `F0_UP_KEY` shifts pitch during RVC conversion |
| API | Application Programming Interface | The HTTP interface exposed on each service port for pipeline orchestration |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 09:45 AM EST.*
