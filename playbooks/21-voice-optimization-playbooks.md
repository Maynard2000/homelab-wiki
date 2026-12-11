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
- **Runtime:** CUDA GPU (`cuda:0`, `is_half=True`, CUDA graph capture disabled) co-resident with `llama-server.service` (`--ctx-size 8192`) at ~10,485 / 11,264 MiB VRAM (~0.4 GB headroom).
- **Service unit:** `raphael-rvc.service`.

---

## End-to-End Audio Pipeline

The full voice pipeline flows through four stages:

1. **Opener playback** — Pre-recorded openers served from `/static/openers/` at 0 ms latency, followed by a 380 ms cadence pause. Whisper `word_end` trimming aligns opener boundaries.
2. **Hop 1 — Base Prosody Synthesis** — Kokoro-82M on `orin-nano:8880` generates 24 kHz mono WAV (~1.7 s latency). The spoken body is capped to the first 2 declarative sentences (up to 260 characters) and fetched in parallel while the opener plays.
3. **Hop 2 — Neural Voice Conversion** — RVC v2 on `z170n:8890` transforms the base prosody into the custom voice profile at 40 kHz output.
4. **DSP normalization** — Peak-scaling and clipping applied before final WAV delivery.

---

## Deployment & Wiring

### Ansible Playbooks

| Playbook | Target | Purpose |
|----------|--------|---------|
| `deploy-orin-multimodal.yml` | `orin-nano` | Kokoro TTS + health endpoint |

The playbook deploys the FastAPI app inline (health check verifies `voice_loaded` via `os.path.exists(VOICE_PATH)`), configures the systemd unit, and opens port 8880.

### Systemd Units

- **`raphael-tts.service`** on `orin-nano` — Kokoro-82M FastAPI server on port 8880.
- **`raphael-rvc.service`** on `z170n` — RVC v2 conversion server on port 8890.

### Recent Hardening Commits

Recent work has tightened the surrounding automation:

- **4-phase state machine** (`3b90bcc`): The harness now runs a strict PLAN → VALIDATE → EXECUTE → UPDATE_STATE cycle, preventing partial or unvalidated mutations.
- **2-stage stall abort** (`dac8ccd`): Watchdog detects hung tasks and aborts after a configurable threshold, with ticket deduplication and max-seq IDs to prevent duplicate alerts.
- **Tool safety invariant** (`f29edaa`): `TOOL SAFETY INVARIANT` synced with `harness_policy.MUTATING_TOOLS` to ensure destructive operations are gated.
- **RAG sync** (`aafa184`, `dfe0085`): `sync_rag` now includes OtterWiki and sends deleted document paths during incremental sync, keeping Qdrant collections current on every commit.

---

## Data Flow Summary

```
User Request
  → Opener (static, 0ms)
  → Kokoro TTS (orin-nano:8880, ~1.7s)
  → RVC v2 (z170n:8890, GPU inference)
  → DSP Normalize (peak-scale, clip, int16 stereo)
  → Final WAV delivered
```

The pipeline is designed for low-latency conversational output: the opener plays instantly while the body text is synthesized in parallel, minimizing perceived delay.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | Converts written text into spoken audio — the core function of Kokoro-82M on `orin-nano`. |
| **STT** | Speech-to-Text | The inverse pipeline (Whisper-based) that captures user voice input; referenced in `_wiki_planner.py` watch lists. |
| **RVC** | Retrieval-based Voice Conversion | Neural model that transforms generic TTS prosody into a custom voice profile on `z170n`. |
| **DSP** | Digital Signal Processing | The normalization stage that prevents clipping and formats audio for delivery. |
| **IVF** | Inverted File Index | The index structure (`IVF298`) used by RVC to speed up voice similarity search during conversion. |
| **PCM** | Pulse-Code Modulation | Raw digital audio format; the pipeline outputs 16-bit PCM for WAV compatibility. |
| **VRAM** | Video RAM | GPU memory — RVC and `llama-server` share ~10.5 GB of 11.3 GB VRAM on `z170n`, leaving tight headroom. |
| **RAG** | Retrieval-Augmented Generation | Used in post-commit workflows to sync documentation into Qdrant for semantic search. |
| **WAV** | Waveform Audio File Format | The container format for synthesized audio output (24 kHz mono from Kokoro, 40 kHz from RVC). |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform — RVC runs inference on `cuda:0` with half-precision (`is_half=True`). |
| **IaC** | Infrastructure as Code | Ansible playbooks (`deploy-orin-multimodal.yml`) define voice service deployment declaratively. |
| **AST** | Abstract Syntax Tree | Used by the repo mapper tool to understand code structure for wiki generation. |

**Key concept — Parallel Opener Fetching:** The pipeline plays a pre-recorded

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 03:26 AM EST.*
