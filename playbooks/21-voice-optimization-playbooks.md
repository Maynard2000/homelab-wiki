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
- **Parameters:** `F0_UP_KEY` (pitch shift, redacted), `is_half=True` for FP16 inference.
- **Runtime:** CUDA GPU (`cuda:0`) co-resident with `llama-server.service` (`--ctx-size 8192`) at ~10,485 / 11,264 MiB VRAM (~0.4 GiB headroom).
- **Service unit:** `raphael-rvc.service` on `z170n:8890`.

---

## End-to-End Audio Pipeline

The full voice response flows through four stages:

1. **Opener playback** — Pre-recorded audio clips served from `/static/openers/` with `0 ms` latency, followed by a `380 ms` cadence pause. Whisper `word_end` trimming ensures natural pacing.
2. **Body capping** — The spoken body is limited to the first 2 declarative sentences (up to 260 characters) and fetched in parallel while the opener plays.
3. **Hop 1 — Base Prosody Synthesis** (`orin-nano:8880`) — Kokoro-82M generates 24 kHz mono WAV with default voice `af_aoede` at speed `0.94`.
4. **Hop 2 — Neural Voice Conversion** (`z170n:8890`) — RVC v2 transforms the base synthesis into the custom voice profile at 40 kHz output.

---

## Deployment & Wiring

### Ansible Playbook

The TTS engine is deployed via `homelab-iac/playbooks/deploy-orin-multimodal.yml`, which:
- Installs Kokoro-82M model weights and dependencies on `orin-nano`.
- Generates the FastAPI application inline (health check + `/v1/audio/speech` endpoint).
- Configures `raphael-tts.service` as a systemd unit.
- Verifies voice model presence via `os.path.exists(VOICE_PATH)` in the health endpoint.

### Systemd Units

| Service | Host | Port |
|---------|------|------|
| `raphael-tts.service` | `orin-nano` (`8880`) | 8880 |
| `raphael-rvc.service` | `z170n` (`8890`) | 8890 |

### VRAM Co-Residency on `z170n`

The RVC service shares GPU memory with `llama-server.service` (LLM inference). Combined usage sits at ~10,485 MiB out of 11,264 MiB available, leaving ~0.4 GiB headroom. CUDA graph capture is disabled to avoid additional memory allocation.

---

## Recent Commit Context

Recent commits relevant to the voice and automation stack:

- **Harness state machine refactor** (`3b90bcc`): Extracted a 4-phase state machine (PLAN → VALIDATE → EXECUTE → UPDATE_STATE) for task execution.
- **Watchdog hardening** (`dac8ccd`): 2-stage stall abort, ticket deduplication, max-seq IDs, and secret redaction.
- **RAG sync updates** (`aafa184`, `dfe0085`): OtterWiki included in `sync_rag`; deleted document paths sent during incremental sync.
- **Tool safety invariant** (`f29edaa`): Synced `TOOL SAFETY INVARIANT` with `harness_policy.MUTATING_TOOLS`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | Converts written text into spoken audio; Kokoro-82M handles this on `orin-nano`. |
| **STT** | Speech-to-Text | The inverse of TTS; Whisper-based STT is used for transcription elsewhere in the lab. |
| **RVC** | Retrieval-based Voice Conversion | Neural model that transforms one voice's timbre onto another; used on `z170n` to apply a custom voice profile. |
| **DSP** | Digital Signal Processing | The normalization stage that prevents audio clipping and formats output to 16-bit PCM. |
| **PCM** | Pulse-Code Modulation | Raw digital audio format; the pipeline outputs `int16` PCM for WAV compatibility. |
| **VRAM** | Video RAM | GPU memory; RVC and LLM inference must share ~11 GiB carefully on `z170n`. |
| **FP16** | Float-16 (Half Precision) | Reduces memory and compute; enabled via `is_half=True` in RVC inference. |
| **IVF298** | Inverted File Index, 298 clusters | The index structure used by RVC for efficient voice feature retrieval during conversion. |
| **RAG** | Retrieval-Augmented Generation | Augments LLM responses with retrieved documents; `sync_rag` keeps the vector store current. |
| **IaC** | Infrastructure as Code | Ansible playbooks (like `deploy-orin-multimodal.yml`) define server configuration declaratively. |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform; both RVC and LLM inference run on CUDA. |
| **API** | Application Programming Interface | The HTTP endpoints (`/v1/audio/speech`, `/health`) that expose voice services programmatically. |
| **WAV** | Waveform Audio File Format | The container format for synthesized audio output (24 kHz mono from Kokoro, 40 kHz from

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 05:13 PM EST.*
