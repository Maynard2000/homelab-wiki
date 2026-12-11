# Voice Optimization Playbooks

## Overview

The voice subsystem in this homelab delivers a full speech pipeline — from text-to-speech synthesis on the **Jetson AGX Orin** through neural voice conversion on **z170n** — orchestrated by Ansible playbooks and systemd services. Recent commits have focused on hardening the deployment pipeline, wiring hang-detection into the task engine, and integrating RAG-backed lesson extraction into the post-commit workflow.

---

## What Is Installed & Configured

### Node Summary

| Node | Role |
|------|------|
| `orin-nano` (`8880`) | TTS synthesis (Kokoro-82M) |
| `z170n` (`8890`) | Neural voice conversion (RVC v2) |

### Kokoro TTS Engine — `orin-nano:8880`

The primary voice service is **Kokoro-82M**, a lightweight neural TTS model deployed via the Ansible playbook `deploy-orin-kokoro.yml`. It runs as `raphael-tts.service` and exposes a FastAPI-based HTTP server:

- **`GET /health`** — Returns engine status, active voice model, and DSP configuration.
- **`POST /v1/audio/speech`** — Accepts JSON with `input` (text), `voice` (default: `af_aoede`), `speed` (default: `0.94`), and `response_format` (default: `wav`). Returns synthesized audio.

**Output specs:** 24 kHz mono WAV with ~1.7 s synthesis latency.

The audio pipeline includes a **DSP normalization stage** that:
- Checks peak amplitude across left/right channels.
- Scales down if peak exceeds 0.96 to prevent clipping.
- Clips samples to the `[-1.0, 1.0]` range.
- Converts to 16-bit PCM stereo (`int16`) for WAV output.

### Neural Voice Conversion (RVC v2) — `z170n:8890`

A second hop converts Kokoro's output into a custom voice profile using **Retrieval-based Voice Conversion (RVC) v2**:

- **Model:** `great_sage_en.pth` + `great_sage_en.index` (IVF298, 40 kHz, 400 epochs trained on 68 verified clips).
- **Runtime:** CUDA GPU (`cuda:0`, `is_half=True`, CUDA graph capture disabled).
- **Service:** `raphael-rvc.service`, co-resident with `llama-server.service` (`--ctx-size 8192`) at ~10,485 / 11,264 MiB VRAM.

### Deployment Playbooks

| Playbook | Target | Purpose |
|----------|--------|---------|
| `deploy-orin-kokoro.yml` | `orin-nano` | Full TTS provisioning |
| `deploy_raphael_train_z170n.yml` | `z170n` | Training workflows |

The Orin playbook handles model loading, DSP setup, and API server configuration. The z170n training playbook invokes `ffmpeg` via subprocess for audio processing tasks.

---

## Voice Pipeline Data Flow

The full voice response follows a multi-hop architecture:

1. **Opener playback** — Whisper `word_end` trimming serves pre-rendered openers from `/static/openers/` at `0 ms`, followed by a `380 ms` cadence pause. The spoken body is capped to the first 2 declarative sentences (up to 260 characters) and fetched in parallel while the opener plays.

2. **Hop 1 — Base Prosody Synthesis** (`orin-nano:8880`) — Kokoro-82M generates 24 kHz mono WAV from text input.

3. **Hop 2 — Neural Voice Conversion** (`z170n:8890`) — RVC v2 transforms the base synthesis into the target voice profile.

---

## Recent Changes & Hardening

Recent commits have focused on **operational safety and RAG integration** rather than new voice features:

| Change | Impact |
|--------|--------|
| Fast-path OOM, incident, and lesson queries to `rag_search` | Reduces latency for troubleshooting queries |
| Route past incident/OOM questions to RAG/tools in `capability_gate` | Prevents LLM hallucination on historical data |
| Prepend matching `docs/LESSONS.md` entries in `rag_search` | Ensures verified lessons surface first |
| Background post-commit lesson extractor and RAG sync | Automates knowledge capture |
| Include OtterWiki in `sync_rag` and sync Qdrant on every commit | Keeps vector store current with wiki content |

These changes wire the voice-adjacent tooling into a **Retrieval-Augmented Generation** loop: when a query matches known incidents or OOM events, the system bypasses the LLM and returns verified lesson entries directly from the RAG index.

---

## How It's Wired Together

### Ports & Services

- **`orin-nano:8880`** — `raphael-tts.service` (Kokoro FastAPI server)
- **`z170n:8890`** — `raphael-rvc.service` (RVC v2 conversion server)
- **`z170n`** — `llama-server.service` (LLM inference, co-resident on GPU)

### Deployment Mechanism

All services are provisioned via **Ansible playbooks** (Infrastructure as Code). The `deploy-orin-kokoro.yml` playbook:
1. Loads the Kokoro-82M model weights onto the Orin.
2. Configures the DSP normalization pipeline.
3. Starts the FastAPI server as a systemd unit.

The z170n playbook handles RVC model training and `ffmpeg`-based audio preprocessing.

### RAG Sync Pipeline

Post-commit hooks now trigger:
1. A background lesson extractor that parses commit context.
2. `sync_rag` which indexes content into **Qdrant** (vector database).
3. OtterWiki content is included in the sync, keeping the wiki and vector store aligned.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | Core service — converts text to audible speech via Kokoro-82M |
| **STT** | Speech-to-Text | Complementary service (Whisper) for voice input processing |
| **RVC** | Retrieval-based Voice Conversion | Second-hop neural conversion that applies the custom voice profile |
| **DSP** | Digital Signal Processing | Normalization stage preventing audio clipping and ensuring consistent levels |
| **RAG** | Retrieval-Augmented Generation | Lets the system answer incident/OOM queries from verified docs instead of hallucinating |
| **PCM** | Pulse-Code Modulation | Raw audio format; output is 16-bit PCM for WAV compatibility |
| **OOM** | Out of Memory | Critical failure mode; fast-path routing ensures OOM incidents are answered instantly from lessons |
| **VRAM** | Video RAM | GPU memory budget — RVC and llama-server share ~10.5 GiB of 11 GiB available |
| **IVF** | Inverted File Index | Index structure used by RVC for efficient voice embedding retrieval |
| **IaC** | Infrastructure as Code | Ansible playbooks provision all voice services reproducibly |
| **WAV** | Waveform Audio File Format | Output container format for synthesized speech |
| **CUDA** | Compute Unified Device Architecture | NVIDIA GPU compute platform used for RVC inference |
| **API** | Application Programming Interface | HTTP endpoints (`/health`, `/v1/audio/speech`) expose TTS functionality |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 11:23 PM EST.*
