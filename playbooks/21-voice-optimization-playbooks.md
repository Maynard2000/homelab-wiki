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
- **Service unit:** `raphael-rvc.service`.

---

## End-to-End Audio Pipeline

The full voice response flows through four stages:

1. **Opener playback** — Pre-recorded openers served from `/static/openers/` with Whisper `word_end` trimming, followed by a 380 ms cadence pause.
2. **Hop 1 — Base prosody synthesis** (`orin-nano:8880`) — Kokoro-82M generates 24 kHz mono WAV (~1.7 s latency). The spoken body is capped to the first 2 declarative sentences (up to 260 characters) and fetched in parallel while the opener plays.
3. **Hop 2 — Neural voice conversion** (`z170n:8890`) — RVC v2 transforms the base prosody into the custom voice profile at 40 kHz.
4. **Output** — Final audio delivered to the client.

---

## Deployment & Wiring

### Ansible Playbook

The playbook `deploy-orin-multimodal.yml` (in `homelab-iac/playbooks/`) provisions the TTS engine on `orin-nano`. It:
- Installs Kokoro-82M model weights and dependencies.
- Writes the FastAPI application code (inline in the playbook via `copy` or `template` modules).
- Configures `raphael-tts.service` as a systemd unit.
- Verifies voice model presence via `os.path.exists(VOICE_PATH)` in the health endpoint.

### Systemd Units

| Unit | Host | Purpose |
|------|------|---------|
| `raphael-tts.service` | `orin-nano` | Kokoro TTS HTTP server |
| `raphael-rvc.service` | `z170n` | RVC v2 voice conversion |

### Recent Hardening (from Git history)

- **Harness state machine** refactored into a 4-phase model: `PLAN → VALIDATE → EXECUTE → UPDATE_STATE` (commit `3b90bcc`).
- **2-stage stall abort** added to the watchdog with ticket deduplication, max-seq IDs, and secret redaction (commit `dac8ccd`).
- **TOOL SAFETY INVARIANT** synced with `harness_policy.MUTATING_TOOLS` (commit `f29edaa`).
- **RAG sync** now includes OtterWiki and sends deleted document paths during incremental `sync_rag` (commits `aafa184`, `dfe0085`).

---

## Data Flow Summary

```
User Request
  → Opener (static, 0 ms) + 380 ms pause
  → POST orin-nano:8880 /v1/audio/speech (Kokoro, 24 kHz mono)
  → POST z170n:8890 (RVC v2, 40 kHz custom voice)
  → Final audio response
```

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | Converts text input into spoken audio — the core function of Kokoro-82M on `orin-nano`. |
| **STT** | Speech-to-Text | The inverse pipeline (Whisper-based); referenced in opener trimming and the broader voice subsystem. |
| **RVC** | Retrieval-based Voice Conversion | Neural model that transforms base TTS prosody into a custom voice profile on `z170n`. |
| **DSP** | Digital Signal Processing | The normalization stage that prevents clipping and formats audio for output. |
| **PCM** | Pulse-Code Modulation | Raw audio format; the pipeline converts to 16-bit PCM `int16` for WAV encoding. |
| **WAV** | Waveform Audio File Format | Container format for synthesized audio output. |
| **FP16** | Float 16-bit (half precision) | RVC runs with `is_half=True` to reduce VRAM usage on the shared GPU. |
| **VRAM** | Video Random-Access Memory | GPU memory; RVC and `llama-server` co-reside with only ~0.4 GiB headroom. |
| **RAG** | Retrieval-Augmented Generation | Used in post-commit lesson extraction; `sync_rag` keeps the vector store current. |
| **IVF298** | Inverted File Index, 298 clusters | The index structure in the RVC model's `.index` file for efficient voice matching. |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU compute platform; both RVC and LLM inference run on CUDA. |
| **IaC** | Infrastructure as Code | Ansible playbooks (`deploy-orin-multimodal.yml`) define all service provisioning declaratively. |
| **FastAPI** | — | Python web framework used to expose the TTS engine as an HTTP API. |
| **MoE** | Mixture of Experts | Not directly used here, but relevant to the broader LLM stack co-resident on `z170n`. |
| **OOM** | Out of Memory | Critical risk given tight VRAM budget (~0

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 05:57 AM EST.*
