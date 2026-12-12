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
- **Service unit:** `raphael-rvc.service` on port `8890`.

---

## End-to-End Voice Pipeline

The full spoken-response flow has three stages:

1. **Opener playback** — Pre-recorded openers served from `/static/openers/` at `0 ms` latency, followed by a `380 ms` cadence pause. Whisper `word_end` trimming ensures natural pacing.
2. **Hop 1 — Base prosody synthesis (`orin-nano:8880`)** — Kokoro-82M generates 24 kHz mono WAV from text. The spoken body is capped to the first 2 declarative sentences (up to 260 characters) and fetched in parallel while the opener plays.
3. **Hop 2 — Neural voice conversion (`z170n:8890`)** — RVC v2 transforms Kokoro's output into the custom voice profile, producing the final 40 kHz audio.

---

## Deployment & Wiring

### Ansible Playbook

The playbook `deploy-orin-multimodal.yml` (in `homelab-iac/playbooks/`) provisions the TTS engine on `orin-nano`. It:
- Installs Kokoro-82M model weights and dependencies.
- Generates the FastAPI application inline (health check + speech endpoint).
- Registers `raphael-tts.service` as a systemd unit.

### Systemd Units

| Unit | Host | Port |
|------|------|------|
| `raphael-tts.service` | `orin-nano` (`8880`) | 8880 |
| `raphael-rvc.service` | `z170n` (`8890`) | 8890 |

### Data Flow

```
Text Input
  → Opener (static, 0ms)
  → Kokoro TTS (orin-nano:8880, 24kHz mono WAV)
  → RVC v2 (z170n:8890, 40kHz custom voice)
  → Final Audio Output
```

### Recent Hardening (from commits)

- **Harness state machine** refactored into a 4-phase model: `PLAN → VALIDATE → EXECUTE → UPDATE_STATE` (commit `3b90bcc`).
- **2-stage stall abort** and **ticket dedup** with max-seq IDs and secret redaction (commit `dac8ccd`).
- **TOOL SAFETY INVARIANT** synced with `harness_policy.MUTATING_TOOLS` (commit `f29edaa`).
- **RAG sync** now includes OtterWiki and sends deleted document paths during incremental `sync_rag` (commits `dfe0085`, `aafa184`).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | Converts written text into spoken audio — the core function of Kokoro-82M on `orin-nano`. |
| **STT** | Speech-to-Text | The inverse pipeline (Whisper-based); referenced in `_wiki_planner.py` for voice input handling. |
| **RVC** | Retrieval-based Voice Conversion | Neural model that transforms TTS output into a target voice profile on `z170n`. |
| **DSP** | Digital Signal Processing | Normalization stage that prevents clipping and formats audio for playback. |
| **PCM** | Pulse-Code Modulation | Raw audio format; output is 16-bit PCM for WAV compatibility. |
| **IVF** | Inverted File Index | Index structure used by RVC (`IVF298`) to speed up voice similarity retrieval during conversion. |
| **FP16** | Float Precision 16-bit | Half-precision floating point (`is_half=True`); reduces VRAM usage for RVC inference. |
| **VRAM** | Video RAM | GPU memory; RVC and llama-server share ~10.5 GiB of 11 GiB available on `z170n`. |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform; both TTS and RVC rely on CUDA acceleration. |
| **RAG** | Retrieval-Augmented Generation | Lesson extraction and knowledge sync integrated into the post-commit workflow. |
| **IaC** | Infrastructure as Code | Ansible playbooks (`deploy-orin-multimodal.yml`) define voice service deployment declaratively. |
| **API** | Application Programming Interface | HTTP endpoints (`/v1/audio/speech`, `/health`) that expose voice services to callers. |
| **WAV** | Waveform Audio File Format | Container format for synthesized audio output (24 kHz mono from TTS, 40 kHz from RVC). |
| **CAD** | CUDA Graph Capture Disabled | RVC runs without CUDA graph capture to avoid VRAM contention with llama-server. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 01:28 PM EST.*
