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
- **Runtime:** CUDA GPU (`cuda:0`), co-resident with `llama-server.service` (`--ctx-size 8192`) at ~10,485 / 11,264 MiB VRAM (~0.4 GiB headroom).
- **Service unit:** `raphael-rvc.service`.

---

## Full Audio Pipeline — End-to-End Data Flow

The voice pipeline is a multi-hop chain designed for low-latency, natural-sounding speech output:

1. **Opener Playback** — Pre-rendered openers are served from `/static/openers/` with `0 ms` latency, followed by a `380 ms` cadence pause. Whisper `word_end` trimming ensures clean transitions.

2. **Body Text Capping** — The spoken body is capped to the first 2 declarative sentences (up to 260 characters) and fetched in parallel while the opener plays.

3. **Hop 1 — Base Prosody Synthesis (`orin-nano:8880`)** — Kokoro-82M generates 24 kHz mono WAV with natural prosody at ~1.7 s latency.

4. **Hop 2 — Neural Voice Conversion (`z170n:8890`)** — RVC v2 transforms Kokoro's output into the custom `great_sage_en` voice profile, resampling to 40 kHz.

---

## Deployment & Wiring

### Ansible Playbook

The TTS engine is deployed via `homelab-iac/playbooks/deploy-orin-multimodal.yml`, which:
- Installs Kokoro-82M model weights and dependencies on `orin-nano`.
- Configures the FastAPI application with `/health` and `/v1/audio/speech` endpoints.
- Sets up `raphael-tts.service` as a systemd unit for automatic startup and restart-on-failure.

### Systemd Services

| Service | Host | Port |
|---------|------|------|
| `raphael-tts.service` | `orin-nano` (`8880`) | 8880 |
| `raphael-rvc.service` | `z170n` (`8890`) | 8890 |

### VRAM Co-Residency on `z170n`

The RVC service shares GPU memory with `llama-server.service` (LLM inference). Combined usage sits at ~10,485 MiB out of 11,264 MiB total VRAM, leaving ~0.4 GiB headroom. CUDA graph capture is disabled on RVC to avoid memory fragmentation conflicts.

### Recent Hardening Commits

Recent work has strengthened the surrounding automation:

- **Harness state machine** — Refactored into a 4-phase model: `PLAN → VALIDATE → EXECUTE → UPDATE_STATE`, making tool execution auditable and resumable.
- **Watchdog & tickets** — 2-stage stall abort, ticket deduplication, max-seq IDs, and secret redaction prevent runaway tasks and credential leaks.
- **RAG sync** — `sync_rag` now includes OtterWiki documents and sends deleted document paths during incremental syncs, keeping the vector store (Qdrant) consistent with the wiki.
- **Tool safety invariant** — `TOOL SAFETY INVARIANT` prompt synced with `harness_policy.MUTATING_TOOLS` to prevent unauthorized state changes.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | Converts written text into audible speech; Kokoro-82M handles this on `orin-nano`. |
| **STT** | Speech-to-Text | The inverse of TTS; transcribes audio into text (referenced in wiki planner for Whisper integration). |
| **RVC** | Retrieval-based Voice Conversion | Neural model that transforms one voice's timbre into another while preserving prosody; used on `z170n` for custom voice profiles. |
| **DSP** | Digital Signal Processing | The normalization stage that prevents clipping and formats audio for playback. |
| **PCM** | Pulse-Code Modulation | Raw digital audio format; the pipeline outputs 16-bit PCM for WAV encoding. |
| **VRAM** | Video RAM | GPU memory; RVC and LLM inference must share it carefully on `z170n`. |
| **RAG** | Retrieval-Augmented Generation | Enhances LLM responses with retrieved documents; `sync_rag` keeps the vector store current with wiki changes. |
| **IVF** | Inverted File Index | Index structure used by RVC's `.index` file for efficient feature retrieval during voice conversion. |
| **WAV** | Waveform Audio File Format | Container format for the synthesized audio output. |
| **IaC** | Infrastructure as Code | Ansible playbooks (`deploy-orin-multimodal.yml`) define voice infrastructure declaratively in version control. |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform; both TTS and RVC rely on CUDA for accelerated inference. |
| **FastAPI** | — | Python web framework used to expose the TTS engine as an HTTP API. |
| **MoE** | Mixture of Experts | Architecture pattern where multiple specialized sub-models route inputs; relevant to LLM co-residency considerations. |
| **OOM** | Out of Memory | Critical failure mode when VRAM is exhausted; the ~0.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 06:30 PM EST.*
