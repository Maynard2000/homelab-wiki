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
- **Parameters:** `F0_UP_KEY` (pitch-shift key, value redacted for security).
- **Runtime:** CUDA GPU (`cuda:0`, `is_half=True`, CUDA graph capture disabled).
- **VRAM co-residency:** Runs alongside `llama-server.service` (`--ctx-size 8192`) at ~10,485 / 11,264 MiB VRAM (~0.4 GiB headroom).
- **Host:** `z170n` (`192.168.1.100`), port **8890**.
- **Systemd unit:** `raphael-rvc.service`.

### Orchestration Layer

The orchestration layer on `pi4-worker-01` (`192.168.1.60`, port 5000) coordinates the full pipeline:

1. **Opener playback:** Pre-recorded openers are served from `/static/openers/` at 0 ms latency, followed by a 380 ms cadence pause.
2. **Body synthesis:** The spoken body is capped to the first 2 declarative sentences (up to 260 characters) and fetched in parallel while the opener plays.
3. **Hop dispatch:** Text is sent to Kokoro on `orin-nano:8880` for base prosody synthesis, then the resulting WAV is forwarded to RVC on `z170n:8890` for neural voice conversion.

## Deployment & Wiring

### Ansible Playbooks

| Playbook | Target | Purpose |
|----------|--------|---------|
| `deploy-orin-multimodal.yml` | `orin-nano` | Deploy Kokoro TTS, verify voice model files |
| *(RVC deploy)* | `z170n` | Deploy RVC v2 model + index, configure CUDA runtime |

The `deploy-orin-multimodal.yml` playbook includes a health-check task that confirms the voice model file exists on disk (`os.path.exists(VOICE_PATH)`) and returns `{"status": "ok", "voice_loaded": true}`.

### Systemd Units

- **`raphael-tts.service`** — Keeps Kokoro TTS alive on `orin-nano`. Restarts on failure.
- **`raphael-rvc.service`** — Keeps RVC voice conversion alive on `z170n`. Configured with CUDA device pinning.

### Data Flow

```
Text Input
  → pi4-worker-01:5000 (orchestrator)
    → orin-nano:8880 (Kokoro TTS → 24 kHz WAV)
      → z170n:8890 (RVC conversion → 40 kHz WAV)
        → Audio output to client
```

### Recent Changes (from Git)

- **Tool safety invariant sync** (`f29edaa`): The harness policy's `MUTATING_TOOLS` list is now synchronized with the prompt-level tool safety invariant, ensuring voice-triggered tool calls respect mutation guards.
- **2-stage stall abort** (`dac8ccd`): Watchdog and ticket systems now use a two-stage abort mechanism with ticket deduplication, max-sequence IDs, and secret redaction — preventing runaway voice sessions from spawning duplicate tickets or leaking credentials.
- **4-phase state machine** (`3b90bcc`): The harness was refactored into PLAN → VALIDATE → EXECUTE → UPDATE_STATE phases, giving voice-initiated actions a structured execution lifecycle.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| TTS | Text-to-Speech | Converts written text into audio; Kokoro-82M is the engine used on `orin-nano` |
| STT | Speech-to-Text | The inverse of TTS; captures user voice input (handled by faster-whisper elsewhere in the lab) |
| RVC | Retrieval-based Voice Conversion | Neural model that transforms generic TTS output into a specific target voice (the "Great Sage" persona) |
| IVF | Inverted File Index | Data structure used in RVC's `.index` file for efficient feature retrieval during voice conversion |
| CUDA | Compute Unified Device Architecture | NVIDIA's GPU computing platform; RVC requires CUDA for real-time inference |
| VRAM | Video RAM | Memory on the GPU; RVC and llama-server share ~10.5 GiB of 11 GiB VRAM on `z170n` |
| WAV | Waveform Audio File Format | Uncompressed audio container used for intermediate pipeline output |
| F0 | Fundamental Frequency (pitch) | `F0_UP_KEY` shifts the pitch of converted audio to match the target voice |
| IaC | Infrastructure as Code | Ansible playbooks that declaratively deploy and configure voice services |
| systemd | System and Service Manager | Linux init system; `raphael-tts.service` and `raphael-rvc.service` ensure voice engines auto-restart |
| KV-cache | Key-Value Cache | GPU memory used by llama-server for attention; its `--ctx-size 8192` setting competes with RVC for VRAM |
| OOM | Out of Memory | Critical risk on `z170n` where RVC and llama-server share VRAM with only ~0.4 GiB headroom |
| MiB | Mebibyte | Binary unit of memory (1 MiB = 1,04

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 05:16 PM EST.*
