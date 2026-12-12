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
- **Service:** `raphael-rvc.service` on `z170n:8890`.

---

## End-to-End Audio Pipeline

The full voice response flows through four stages:

1. **Opener playback** — Pre-recorded openers served from `/static/openers/` at 0 ms latency, followed by a 380 ms cadence pause. Whisper `word_end` trimming ensures clean transitions.
2. **Hop 1 — Base Prosody Synthesis** (`orin-nano:8880`) — Kokoro-82M generates 24 kHz mono WAV. The spoken body is capped to the first 2 declarative sentences (up to 260 characters) and fetched in parallel while the opener plays.
3. **Hop 2 — Neural Voice Conversion** (`z170n:8890`) — RVC v2 transforms the synthesized audio into the custom voice profile at 40 kHz.
4. **Final output** — DSP-normalized, clipped, and encoded as 16-bit PCM stereo WAV for delivery.

---

## Deployment & Wiring

### Ansible Playbook

The playbook `deploy-orin-multimodal.yml` (in `homelab-iac/playbooks/`) provisions the TTS engine on `orin-nano`. It:

- Installs Kokoro-82M model weights and dependencies.
- Generates the FastAPI application inline (health endpoint, speech endpoint).
- Configures `raphael-tts.service` as a systemd unit.
- Validates voice model presence via `os.path.exists(VOICE_PATH)` in the health check.

### Systemd Units

| Unit | Host | Port |
|------|------|------|
| `raphael-tts.service` | `orin-nano` (`8880`) | 8880 |
| `raphael-rvc.service` | `z170n` (`8890`) | 8890 |

### VRAM Co-Residency on `z170n`

RVC v2 shares GPU memory with `llama-server.service` (LLM inference). Combined usage sits at ~10,485 MiB out of 11,264 MiB total VRAM, leaving ~0.4 GiB headroom. CUDA graph capture is disabled to avoid memory fragmentation.

### Recent Hardening Commits

Recent commits have strengthened the surrounding automation:

- **Harness state machine** refactored into a 4-phase model: `PLAN → VALIDATE → EXECUTE → UPDATE_STATE`.
- **Watchdog stall detection** now uses a 2-stage abort mechanism with ticket deduplication and max-sequence IDs.
- **RAG sync** (`sync_rag`) now includes OtterWiki documents and sends deleted document paths during incremental syncs.
- **Secret redaction** applied to watchdog and ticket outputs.

---

## Data Flow Summary

```
User Request
  → Opener (0ms, /static/openers/)
  → Kokoro TTS (orin-nano:8880, 24kHz mono WAV, ~1.7s)
  → RVC v2 Conversion (z170n:8890, 40kHz, custom voice)
  → DSP Normalize + int16 PCM stereo
  → Final Audio Output
```

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | Converts written text into spoken audio; Kokoro-82M handles this on `orin-nano`. |
| **STT** | Speech-to-Text | The inverse of TTS; Whisper-based STT provides `word_end` timestamps for opener trimming. |
| **RVC** | Retrieval-based Voice Conversion | Neural model that transforms one voice into another; runs on `z170n` to apply the custom voice profile. |
| **DSP** | Digital Signal Processing | The normalization stage that prevents clipping and formats audio for output. |
| **PCM** | Pulse-Code Modulation | Raw digital audio format; output is encoded as 16-bit PCM stereo WAV. |
| **VRAM** | Video RAM | GPU memory; RVC and llama-server share ~10.5 GiB of 11.3 GiB available on `z170n`. |
| **FP16** | Floating-Point 16-bit | Half-precision mode (`is_half=True`) that reduces VRAM usage and speeds inference. |
| **IVF298** | Inverted File Index, 298 clusters | The search index used by RVC v2 for efficient voice feature retrieval during conversion. |
| **RAG** | Retrieval-Augmented Generation | Used in the post-commit workflow to sync wiki documents into Qdrant for lesson extraction. |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform; both TTS and RVC rely on CUDA for accelerated inference. |
| **IaC** | Infrastructure as Code | The Ansible playbooks (`deploy-orin-multimodal.yml`) that provision and configure voice services reproducibly. |
| **WAV** | Waveform Audio File Format | The container format for audio output

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 10:22 PM EST.*
