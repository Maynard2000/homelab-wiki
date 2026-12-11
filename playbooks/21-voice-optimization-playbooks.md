# Voice Optimization Playbooks

## Overview

The voice subsystem delivers a full speech pipeline — from text-to-speech synthesis on the **Jetson AGX Orin** through neural voice conversion on **z170n** — orchestrated by Ansible playbooks and systemd services. Recent commits have focused on hardening the harness state machine, wiring stall-detection into the task engine, and integrating RAG-backed lesson extraction into the post-commit workflow.

---

## What Is Installed & Configured

### Node Summary

| Node | Role |
|------|------|
| `orin-nano` (`8880`) | TTS synthesis (Kokoro-82M) |
| `z170n` (`8890`) | Neural voice conversion (RVC v2) |

### Kokoro TTS Engine — `orin-nano` (`8880`)

The primary voice service is **Kokoro-82M**, a lightweight neural TTS model deployed via the Ansible playbook `deploy-orin-multimodal.yml`. It runs as `raphael-tts.service` and exposes a FastAPI-based HTTP server:

- **`GET /health`** — Returns engine status, active voice model, and DSP configuration.
- **`POST /v1/audio/speech`** — Accepts JSON with `input` (text), `voice` (default: `af_aoede`), `speed` (default: `0.94`), and `response_format` (default: `wav`). Returns synthesized audio.

**Output specs:** 24 kHz mono WAV with ~1.7 s synthesis latency.

The audio pipeline includes a **DSP normalization stage** that:
- Checks peak amplitude across left/right channels.
- Scales down if peak exceeds 0.96 to prevent clipping.
- Clips samples to the `[-1.0, 1.0]` range.
- Converts to 16-bit PCM stereo (`int16`) for WAV output.

### Neural Voice Conversion (RVC v2) — `z170n` (`8890`)

A second hop converts Kokoro's output into a custom voice profile using **Retrieval-based Voice Conversion (RVC) v2**:

- **Model:** `great_sage_en.pth` + `great_sage_en.index` (IVF298, 40 kHz, 400 epochs trained on 68 verified Mallorie Rodak English dub clips).
- **Parameters:** `F0_UP_KEY` (pitch shift, redacted), half-precision inference (`is_half=True`), CUDA graph capture disabled.
- **Runtime:** CUDA GPU (`cuda:0`), co-resident with `llama-server.service` (`--ctx-size 8192`) at ~10,485 / 11,264 MiB VRAM (~0.4 GB headroom).
- **Service unit:** `raphael-rvc.service`.

---

## End-to-End Audio Pipeline

The full voice response follows a multi-hop flow:

1. **Opener playback** — Pre-recorded openers served from `/static/openers/` at `0 ms` latency, followed by a `380 ms` cadence pause. Whisper `word_end` trimming ensures clean transitions.
2. **Body capping** — The spoken body is capped to the first 2 declarative sentences (up to 260 characters) and fetched in parallel while the opener plays.
3. **Hop 1 — Base Prosody Synthesis** (`orin-nano:8880`) — Kokoro-82M generates 24 kHz mono WAV with natural prosody.
4. **Hop 2 — Neural Voice Conversion** (`z170n:8890`) — RVC v2 transforms the base voice into the custom profile at 40 kHz output.

---

## Deployment & Wiring

### Ansible Playbook

The playbook `deploy-orin-multimodal.yml` (in `homelab-iac/playbooks/`) handles:

- Installing Kokoro-82M model weights and dependencies on `orin-nano`.
- Configuring the FastAPI app with `/health` and `/v1/audio/speech` endpoints.
- Setting up `raphael-tts.service` as a systemd unit.
- Verifying voice model presence via `os.path.exists(VOICE_PATH)` in the health check.

### Systemd Units

| Unit | Host | Purpose |
|------|------|---------|
| `raphael-tts.service` | `orin-nano` | Kokoro TTS FastAPI server |
| `raphael-rvc.service` | `z170n` | RVC v2 voice conversion |

### VRAM Co-Residency on `z170n`

The RVC service shares GPU memory with `llama-server.service`. Total usage sits at ~10,485 MiB out of 11,264 MiB available, leaving ~0.4 GB headroom. CUDA graph capture is disabled to avoid additional memory allocation that could trigger OOM conditions.

---

## Recent Hardening & Integration

Recent commits have strengthened the surrounding infrastructure:

- **Harness state machine** — Refactored into a 4-phase model: `PLAN → VALIDATE → EXECUTE → UPDATE_STATE`, making tool execution more predictable and auditable.
- **Stall detection** — 2-stage stall abort logic with ticket deduplication and max-sequence IDs prevents runaway tasks.
- **RAG sync** — `sync_rag` now includes OtterWiki documents and sends deleted document paths during incremental syncs, keeping the vector store (Qdrant) consistent.
- **Tool safety** — `TOOL SAFETY INVARIANT` synced with `harness_policy.MUTATING_TOOLS` to ensure destructive operations are properly gated.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | Converts written text into spoken audio; Kokoro-82M handles this on `orin-nano` |
| **STT** | Speech-to-Text | Converts spoken audio into text (Whisper); the inverse of TTS in the voice pipeline |
| **RVC** | Retrieval-based Voice Conversion | Neural model that transforms one voice into another using feature retrieval; runs on `z170n` |
| **DSP** | Digital Signal Processing | The normalization stage that prevents clipping and formats audio output |
| **PCM** | Pulse-Code Modulation | Raw audio format; output is 16-bit PCM for WAV compatibility |
| **VRAM** | Video Random-Access Memory | GPU memory; RVC and llama-server must share it carefully (~0.4 GB headroom) |
| **OOM** | Out of Memory | Critical failure when VRAM is exhausted; CUDA graph capture disabled to avoid this |
| **RAG** | Retrieval-Augmented Generation | Enhances LLM responses with retrieved documents; `sync_rag` keeps Qdrant in sync |
| **IVF** | Inverted File Index | Index structure used by RVC's `.index` file for efficient feature retrieval (IVF298) |
| **WAV** | Waveform Audio File Format | Container format for the synthesized audio output |
| **IaC** | Infrastructure as Code | Ansible playbooks (`deploy-orin-multimodal.yml`) define voice infrastructure declaratively |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform; both TTS and RVC leverage CUDA acceleration |
| **API** | Application Programming Interface | The HTTP endpoints (`/v1/audio/speech`, `/health`) that expose voice services |
| **KV-cache** | Key-Value Cache | GPU memory used by llama-server to store attention keys/values; competes with RVC for VRAM |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 02:44 PM EST.*
