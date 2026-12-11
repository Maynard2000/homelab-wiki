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
- **Parameters:** `F0_UP_KEY` (pitch shift, redacted in canonical docs).
- **Runtime:** CUDA GPU (`cuda:0`, `is_half=True`, CUDA graph capture disabled), co-resident with `llama-server.service` (`--ctx-size 8192`) at ~10,485 / 11,264 MiB VRAM (~0.4 GiB headroom).
- **Service unit:** `raphael-rvc.service`.

---

## Full Audio Pipeline — End-to-End Flow

The voice pipeline is a multi-hop chain designed for low-latency, natural-sounding speech output:

1. **Opener Playback** — Pre-rendered opener audio is served from `/static/openers/` with `0 ms` latency, followed by a `380 ms` cadence pause. The spoken body is capped to the first 2 declarative sentences (up to 260 characters) and fetched in parallel while the opener plays. Whisper `word_end` trimming ensures clean word boundaries.

2. **Hop 1 — Base Prosody Synthesis (`orin-nano:8880`)** — Kokoro-82M generates 24 kHz mono WAV with natural prosody. Voice: `af_aoede`, speed: `0.94`. Synthesis latency: ~1.7 s.

3. **Hop 2 — Neural Voice Conversion (`z170n:8890`)** — RVC v2 transforms Kokoro's output into the custom `great_sage_en` voice profile. Runs on CUDA with half-precision inference.

---

## Deployment & Wiring

### Ansible Playbook

The TTS engine is deployed via `homelab-iac/playbooks/deploy-orin-multimodal.yml`. This playbook:

- Installs Kokoro-82M model weights and dependencies on `orin-nano`.
- Configures the FastAPI application with `/health` and `/v1/audio/speech` endpoints.
- Sets up `raphael-tts.service` as a systemd unit for automatic restart and boot-time activation.
- Validates deployment by checking `voice_loaded` (model file existence) and returning `{"status": "ok"}`.

### Systemd Units

| Unit | Host | Purpose |
|------|------|---------|
| `raphael-tts.service` | `orin-nano` | Kokoro TTS FastAPI server |
| `raphael-rvc.service` | `z170n` | RVC v2 voice conversion |

### VRAM Co-Residency on `z170n`

The RVC service shares GPU memory with `llama-server.service` (the local LLM inference server). Combined usage sits at ~10,485 MiB out of 11,264 MiB total VRAM, leaving ~0.4 GiB headroom. This tight budget means:

- CUDA graph capture is disabled for RVC to avoid additional memory allocation.
- Half-precision (`is_half=True`) inference reduces the RVC footprint.
- The `--ctx-size 8192` on llama-server is tuned to fit within the shared budget.

### Recent Hardening Commits

Recent work has improved the voice-adjacent infrastructure:

- **Harness state machine** — Refactored into a 4-phase model: `PLAN → VALIDATE → EXECUTE → UPDATE_STATE`, making voice task orchestration more predictable.
- **Stall detection** — 2-stage stall abort prevents hung voice synthesis tasks from blocking the pipeline.
- **RAG sync** — `sync_rag` now includes OtterWiki and syncs Qdrant on every commit, ensuring voice-related documentation stays indexed for retrieval.
- **Tool safety** — `TOOL SAFETY INVARIANT` synced with `harness_policy.MUTATING_TOOLS` to prevent accidental destructive operations during voice pipeline management.

---

## Data Flow Summary

```
User Request
  → Opener (pre-rendered, /static/openers/, 0ms)
  → Kokoro TTS (orin-nano:8880, ~1.7s, 24kHz mono WAV)
  → DSP Normalization (peak check, clip, int16 stereo)
  → RVC v2 Conversion (z170n:8890, CUDA, 40kHz output)
  → Final Audio Stream
```

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | Converts written text into spoken audio — the core function of Kokoro-82M on `orin-nano`. |
| **STT** | Speech-to-Text | The inverse of TTS; referenced in the wiki planner alongside voice services. |
| **RVC** | Retrieval-based Voice Conversion | Neural model that transforms one voice's timbre onto another's prosody — used on `z170n` for custom voice profiles. |
| **DSP** | Digital Signal Processing | The normalization stage that prevents clipping and formats audio for playback. |
| **PCM** | Pulse-Code Modulation | Raw digital audio format; the pipeline outputs 16-bit PCM for WAV encoding. |
| **VRAM** | Video RAM | GPU memory; tightly budgeted on `z170n` between RVC and llama-server. |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform; RVC runs on `cuda:0` with half-precision. |
| **IVF** | Inverted File Index | Index structure used by RVC's `.index` file (IVF298 = 298 clusters

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 07:10 AM EST.*
