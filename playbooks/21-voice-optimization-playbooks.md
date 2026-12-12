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
- **Parameters:** `F0_UP_KEY` (pitch shift, redacted in docs), half-precision inference (`is_half=True`).
- **Runtime:** CUDA GPU (`cuda:0`), co-resident with `llama-server.service` (`--ctx-size 8192`) at ~10,485 / 11,264 MiB VRAM (~0.4 GiB headroom).
- **Service unit:** `raphael-rvc.service`.

---

## End-to-End Audio Pipeline

The full voice response follows a multi-hop flow:

1. **Opener playback** — Pre-recorded openers served from `/static/openers/` with `0 ms` latency, followed by a `380 ms` cadence pause. Whisper `word_end` trimming aligns timing.
2. **Hop 1 — Base Prosody Synthesis** (`orin-nano:8880`) — Kokoro-82M generates 24 kHz mono WAV. The spoken body is capped to the first 2 declarative sentences (up to 260 characters) and fetched in parallel while the opener plays.
3. **Hop 2 — Neural Voice Conversion** (`z170n:8890`) — RVC v2 transforms the base prosody into the custom voice profile at 40 kHz output.

---

## Deployment & Wiring

### Ansible Playbook

The playbook `deploy-orin-multimodal.yml` (in `homelab-iac/playbooks/`) handles:

- Installing Kokoro-82M model weights and dependencies on `orin-nano`.
- Configuring the FastAPI app with `/health` and `/v1/audio/speech` endpoints.
- Setting up `raphael-tts.service` as a systemd unit.
- Verifying voice model presence via `os.path.exists(VOICE_PATH)`.

### Systemd Units

| Unit | Host | Purpose |
|------|------|---------|
| `raphael-tts.service` | `orin-nano` | Kokoro TTS HTTP server |
| `raphael-rvc.service` | `z170n` | RVC v2 voice conversion |

### VRAM Co-Residency on `z170n`

The RVC service shares GPU memory with `llama-server.service`. Combined usage sits at ~10,485 MiB out of 11,264 MiB total, leaving ~0.4 GiB headroom. CUDA graph capture is disabled to avoid additional memory allocation.

---

## Recent Commit Context

Recent commits relevant to the voice and automation stack:

- **Harness state machine refactor** (`3b90bcc`): Extracted a 4-phase state machine (PLAN → VALIDATE → EXECUTE → UPDATE_STATE) for task execution.
- **Stall-detection hardening** (`dac8ccd`): 2-stage stall abort, ticket dedup, max-seq IDs, and secret redaction in the watchdog.
- **RAG sync updates** (`aafa184`, `dfe0085`): OtterWiki included in `sync_rag`; deleted document paths sent during incremental sync; Qdrant synced on every commit.
- **Tool safety invariant** (`f29edaa`): Synced `TOOL SAFETY INVARIANT` with `harness_policy.MUTATING_TOOLS`.

These changes don't alter the voice pipeline endpoints directly but harden the orchestration layer that triggers voice responses.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | Converts written text into spoken audio — the core function of Kokoro-82M on `orin-nano`. |
| **STT** | Speech-to-Text | The inverse pipeline (Whisper-based) that captures user voice input; referenced in `_wiki_planner.py` watch lists. |
| **RVC** | Retrieval-based Voice Conversion | Neural model that transforms base TTS prosody into a custom voice profile on `z170n`. |
| **DSP** | Digital Signal Processing | The normalization stage that prevents clipping and formats audio for playback. |
| **PCM** | Pulse-Code Modulation | Raw digital audio format; the pipeline outputs 16-bit PCM for WAV encoding. |
| **VRAM** | Video RAM | GPU memory; RVC and `llama-server` share ~10.5 GiB of 11 GiB on `z170n`. |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform used for both RVC inference and LLM serving. |
| **IVF298** | Inverted File Index (298 centroids) | The search index used by RVC to find nearest-neighbor voice features during conversion. |
| **RAG** | Retrieval-Augmented Generation | The system that syncs wiki/docs into Qdrant for context-aware responses; recent commits expanded sync coverage. |
| **IaC** | Infrastructure as Code | Ansible playbooks (like `deploy-orin-multimodal.yml`) that declaratively configure voice nodes. |
| **WAV** | Waveform Audio File Format | The container format for synthesized audio output. |
| **F0** | Fundamental Frequency (pitch) | `F0_UP_KEY` shifts the pitch of converted voice to match the target profile. |
| **AST** | Abstract Syntax Tree | Used by the repo mapper tool; referenced in wiki planner alongside voice services. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 09:42 AM EST.*
