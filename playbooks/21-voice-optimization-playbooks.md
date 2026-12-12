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
- **Parameters:** `F0_UP_KEY` (pitch shift, redacted), half-precision inference (`is_half=True`).
- **Runtime:** CUDA GPU (`cuda:0`), co-resident with `llama-server.service` (`--ctx-size 8192`) at ~10,485 / 11,264 MiB VRAM (~0.4 GiB headroom).
- **Service unit:** `raphael-rvc.service`.

---

## Full Speech Pipeline — End-to-End Data Flow

The voice output pipeline has three stages, designed for low perceived latency:

### Stage 0 — Opener Playback

Pre-recorded opener audio files are served from `/static/openers/` with **0 ms** fetch latency, followed by a **380 ms** cadence pause before the spoken body begins.

### Stage 1 — Body Text Capping

The spoken body is capped to the **first 2 declarative sentences** (up to 260 characters) and fetched in parallel while the opener plays. This keeps total perceived latency low.

### Stage 2 — Hop 1: Base Prosody Synthesis (`orin-nano:8880`)

- Engine: Kokoro-82M (`voice="af_aoede"`, `speed=0.94`).
- Output: 24 kHz mono WAV (~1.7 s synthesis latency).

### Stage 3 — Hop 2: Neural Voice Conversion (`z170n:8890`)

- Model: Custom RVC v2 `great_sage_en` profile.
- Converts Kokoro's prosody into the target voice timbre.
- Output: 40 kHz WAV with the custom voice character.

---

## Deployment & Wiring

### Ansible Playbook

The TTS engine is deployed via `homelab-iac/playbooks/deploy-orin-multimodal.yml`, which:
- Installs Kokoro-82M model weights and dependencies on `orin-nano`.
- Configures the FastAPI application with `/health` and `/v1/audio/speech` endpoints.
- Sets up `raphael-tts.service` as a systemd unit.
- Verifies voice model presence at startup (`voice_loaded` check).

### Systemd Units

| Service | Host | Port |
|---------|------|------|
| `raphael-tts.service` | `orin-nano` (`8880`) | 8880 |
| `raphael-rvc.service` | `z170n` (`8890`) | 8890 |

### VRAM Co-Residency on `z170n`

The RVC service shares GPU memory with `llama-server.service` (LLM inference). Total usage sits at ~10,485 MiB out of 11,264 MiB available, leaving ~0.4 GiB headroom. CUDA graph capture is disabled to avoid additional memory pressure.

---

## Recent Commit Context

Recent commits relevant to the voice and automation stack:

- **Harness state machine refactor** (`3b90bcc`): Extracted a 4-phase state machine (PLAN → VALIDATE → EXECUTE → UPDATE_STATE) for task execution.
- **Watchdog hardening** (`dac8ccd`): 2-stage stall abort, ticket dedup, max-seq IDs, and secret redaction.
- **Tool safety invariant** (`f29edaa`): Synced `TOOL SAFETY INVARIANT` with `harness_policy.MUTATING_TOOLS`.
- **RAG sync updates** (`aafa184`, `dfe0085`): OtterWiki included in `sync_rag`; deleted document paths sent during incremental sync.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | Converts written text into spoken audio — the core function of Kokoro-82M on `orin-nano`. |
| **STT** | Speech-to-Text | The inverse of TTS; converts spoken audio into text (used elsewhere in the lab via Whisper). |
| **RVC** | Retrieval-based Voice Conversion | Neural model that transforms one voice's timbre into another while preserving prosody — used on `z170n`. |
| **DSP** | Digital Signal Processing | The normalization stage that prevents clipping and formats audio for output. |
| **PCM** | Pulse-Code Modulation | Raw audio format; the pipeline outputs 16-bit PCM for WAV compatibility. |
| **VRAM** | Video RAM | GPU memory; RVC and llama-server must share it carefully on `z170n`. |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform; both RVC and llama-server run on CUDA. |
| **IVF298** | Inverted File Index (298 centroids) | The search index used by RVC to find matching voice features during conversion. |
| **WAV** | Waveform Audio File Format | The container format for synthesized audio output. |
| **API** | Application Programming Interface | The HTTP interface (`/v1/audio/speech`) that clients call to request speech. |
| **RAG** | Retrieval-Augmented Generation | Used in the post-commit workflow to search indexed knowledge before generating responses. |
| **IaC** | Infrastructure as Code | Ansible playbooks like `deploy-orin-multimodal.yml` define server setup in version-controlled code. |
| **F0** | Fundamental Frequency (pitch) | `F0_UP_KEY` shifts the pitch of converted audio to match the

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 02:08 AM EST.*
