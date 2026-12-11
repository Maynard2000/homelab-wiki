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
- **Parameters:** `F0_UP_KEY` (pitch shift, redacted in docs), `is_half=True` for FP16 inference.
- **Runtime:** CUDA GPU (`cuda:0`) with CUDA graph capture disabled, co-resident with `llama-server.service` (`--ctx-size 8192`) at ~10,485 / 11,264 MiB VRAM (~0.4 GiB headroom).
- **Service unit:** `raphael-rvc.service`.

---

## Full Audio Pipeline — End-to-End Flow

The voice pipeline is a multi-hop chain designed for low-latency spoken responses:

1. **Opener playback** — Pre-recorded openers are served from `/static/openers/` at `0 ms` latency, followed by a `380 ms` cadence pause. Whisper `word_end` trimming aligns the transition.
2. **Body text capping** — The spoken body is capped to the first 2 declarative sentences (up to 260 characters) and fetched in parallel while the opener plays.
3. **Hop 1 — Base Prosody Synthesis (`orin-nano:8880`)** — Kokoro-82M generates 24 kHz mono WAV with natural prosody (~1.7 s latency).
4. **Hop 2 — Neural Voice Conversion (`z170n:8890`)** — RVC v2 transforms the base voice into the custom `great_sage_en` profile at 40 kHz output.

---

## Deployment & Wiring

### Ansible Playbook

The TTS engine is deployed via `homelab-iac/playbooks/deploy-orin-multimodal.yml`, which:
- Installs Kokoro-82M model weights and dependencies on `orin-nano`.
- Generates the FastAPI application inline (health endpoint checks `VOICE_PATH` existence).
- Configures `raphael-tts.service` as a systemd unit.

### Systemd Units

| Service | Host | Port |
|---------|------|------|
| `raphael-tts.service` | `orin-nano` (`8880`) | 8880 |
| `raphael-rvc.service` | `z170n` (`8890`) | 8890 |

### VRAM Co-Residency on `z170n`

The RVC service shares GPU memory with `llama-server.service` (LLM inference). Combined usage is ~10,485 MiB out of 11,264 MiB available, leaving ~0.4 GiB headroom. CUDA graph capture is disabled on RVC to avoid memory fragmentation conflicts.

### Recent Hardening (from commits)

- **Harness state machine** refactored into a 4-phase model: `PLAN → VALIDATE → EXECUTE → UPDATE_STATE` (commit `3b90bcc`).
- **2-stage stall abort** added to the watchdog with ticket dedup, max-seq IDs, and secret redaction (commit `dac8ccd`).
- **TOOL SAFETY INVARIANT** synced with `harness_policy.MUTATING_TOOLS` (commit `f29edaa`).
- **RAG sync** now includes OtterWiki and sends deleted document paths during incremental `sync_rag` (commits `dfe0085`, `aafa184`).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | Converts written text into spoken audio — the core function of Kokoro-82M on `orin-nano`. |
| **STT** | Speech-to-Text | The inverse pipeline (Whisper-based) that captures user voice input; referenced in `_wiki_planner.py` watch lists. |
| **RVC** | Retrieval-based Voice Conversion | Neural model that transforms a base TTS voice into a target voice profile using feature retrieval from an index. |
| **DSP** | Digital Signal Processing | The normalization stage that prevents clipping and formats audio for playback. |
| **PCM** | Pulse-Code Modulation | Raw digital audio format; the pipeline outputs 16-bit PCM for WAV encoding. |
| **IVF** | Inverted File (index) | The `.index` file in RVC uses an IVF298 structure to speed up nearest-neighbor retrieval during voice conversion. |
| **VRAM** | Video RAM | GPU memory; RVC and llama-server must co-exist within the 11,264 MiB budget on `z170n`. |
| **FP16** | Float-16 (half precision) | `is_half=True` enables FP16 inference to reduce VRAM usage and increase throughput. |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform; both RVC and llama-server run on `cuda:0`. |
| **RAG** | Retrieval-Augmented Generation | Used in post-commit workflows to search indexed knowledge before generating responses. |
| **IaC** | Infrastructure as Code | Ansible playbooks in `homelab-iac/` define all service deployments declaratively. |
| **AST** | Abstract Syntax Tree | Used by the repo mapper to understand code structure for wiki generation. |
| **KV-cache** | Key-Value Cache | GPU memory allocated for LLM context (`--ctx-size 8192`); competes with RVC for VRAM. |
| **OOM** | Out of Memory | The risk when RVC + llama-server exceed available VRAM; ~0.4 GiB headroom is the

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 10:55 AM EST.*
