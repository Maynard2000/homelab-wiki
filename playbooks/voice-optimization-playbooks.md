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
- **Parameters:** `F0_UP_KEY` (pitch-shift key, value redacted for security).

### Hop 3 — Orchestration & Web API

- **Host:** `pi4-worker-01` (`192.168.1.60`), port **5000**.
- **Role:** Receives text payloads, fans out requests to Hop 1 and Hop 2 in sequence, and returns the final audio stream.
- **Playbook:** Deployed via the multimodal playbook chain.

## Latency Optimization Strategy

The pipeline is designed so that the user hears speech as fast as possible:

1. **Opener playback:** Pre-recorded openers are served from `/static/openers/` at **0 ms** latency, followed by a **380 ms** cadence pause.
2. **Parallel body fetch:** The spoken body is capped to the first 2 declarative sentences (up to 260 characters) and fetched in parallel while the opener plays.
3. **Whisper `word_end` trimming:** Used on the STT side to reduce trailing silence before the pipeline hands off to TTS.

This means the perceived latency from "response ready" to "first spoken word" is dominated by the opener duration plus the 380 ms pause, with the Kokoro + RVC synthesis happening behind the scenes.

## Deployment & Wiring

### Ansible Playbooks

The voice stack is deployed through `homelab-iac/playbooks/deploy-orin-multimodal.yml`, which:

- Installs Kokoro-82M on `orin-nano` and verifies voice model files exist on disk.
- Configures `raphael-tts.service` as a systemd unit bound to port 8880.
- Ensures the RVC model files (`great_sage_en.pth`, `great_sage_en.index`) are present on `z170n`.

### Systemd Units

| Unit | Host | Purpose |
|------|------|---------|
| `raphael-tts.service` | `orin-nano` | Kokoro TTS on :8880 |
| `raphael-rvc.service` | `z170n` | RVC voice conversion on :8890 |

### Data Flow

```
Text Input
  → pi4-worker-01:5000 (orchestrator)
    → orin-nano:8880 (Kokoro TTS → 24 kHz WAV)
      → z170n:8890 (RVC conversion → 40 kHz WAV)
        → Final audio returned to client
```

### VRAM Co-Residency on `z170n`

The RVC service shares GPU memory with `llama-server.service` (the local LLM inference server). Combined usage is ~10,485 MiB out of 11,264 MiB available, leaving roughly 0.4 GiB headroom. CUDA graph capture is disabled for RVC to avoid additional VRAM spikes.

## Recent Changes (from Git Log)

- **Harness state machine refactor** (`3b90bcc`): The tool-calling harness now uses a 4-phase state machine (PLAN → VALIDATE → EXECUTE → UPDATE_STATE), which governs how voice-triggered actions are dispatched.
- **Tool safety invariant sync** (`f29edaa`): `TOOL SAFETY INVARIANT` is now synced with `harness_policy.MUTATING_TOOLS`, ensuring voice-initiated tool calls respect mutation guards.
- **Watchdog hardening** (`dac8ccd`): 2-stage stall abort and ticket dedup prevent runaway voice sessions from hanging the pipeline.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | Converts written text into audio; Kokoro-82M is the engine used in Hop 1. |
| **STT** | Speech-to-Text | Converts spoken audio into text; Whisper's `word_end` trimming feeds the pipeline. |
| **RVC** | Retrieval-based Voice Conversion | Takes a generic TTS voice and transforms it into a target speaker's timbre (Hop 2). |
| **IVF** | Inverted File Index | The indexing structure inside RVC's `.index` file; IVF298 means 298 centroid clusters for fast feature retrieval. |
| **VRAM** | Video RAM | GPU memory; RVC and llama-server must co-exist within the 11,264 MiB budget on `z170n`. |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform; RVC runs on `cuda:0` with half-precision (`is_half=True`). |
| **WAV** | Waveform Audio File Format | The uncompressed audio container used for intermediate pipeline outputs. |
| **IaC** | Infrastructure as

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 03:28 AM EST.*
