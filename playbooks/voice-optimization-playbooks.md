# Voice Optimization Playbooks

## Overview

The homelab's voice pipeline is a multi-hop, latency-optimized chain that converts text into a natural-sounding spoken response. Rather than a single monolithic service, the architecture splits work across three machines — each handling one stage of the pipeline — orchestrated by Ansible playbooks and kept alive by dedicated systemd units.

## Pipeline Architecture at a Glance

| Node | Role | Key Port |
|------|------|----------|
| `orin-nano` (`192.168.1.50`) | Base prosody synthesis (TTS) | 8880 |
| `z170n` (`192.168.1.100`) | Neural voice conversion (RVC) | 8890 |
| `pi4-worker-01` (`192.168.1.60`) | Web API / orchestration | 5000 |

> **Note:** The existing wiki page previously listed Kokoro on port 8080/8443 and a separate Web API on port 5000. Canonical sources confirm Kokoro now runs on **port 8880** on `orin-nano`, and a second hop — **RVC voice conversion on port 8890** on `z170n` — has been added. The stale port references (8080, 8443) and the standalone "Web API" description are **pruned** as outdated.

## Service Details

### Hop 1 — Base Prosody Synthesis (Kokoro TTS)

- **Engine:** Kokoro-82M, a lightweight neural text-to-speech model.
- **Voice profile:** `af_aoede` at `speed=0.94`.
- **Output:** 24 kHz mono WAV, ~1.7 s synthesis latency.
- **Host:** `orin-nano` (`192.168.1.50`), port **8880**.
- **Systemd unit:** `raphael-tts.service`.
- **Playbook:** `homelab-iac/playbooks/deploy-orin-multimodal.yml` — deploys the TTS engine and verifies voice model files are present on disk.

### Hop 2 — Neural Voice Conversion (RVC)

- **Model:** Custom RVC v2 checkpoint `great_sage_en.pth` + `great_sage_en.index` (IVF298, 40 kHz, 400 epochs trained on 68 verified Mallorie Rodak English dub clips).
- **Runtime:** CUDA GPU (`cuda:0`, `is_half=True`, CUDA graph capture disabled).
- **Co-residency:** Shares `z170n` GPU with `llama-server.service` (`--ctx-size 8192`) at ~10,485 / 11,264 MiB VRAM (~0.4 GiB headroom).
- **Parameters:** `F0_UP_KEY` (pitch shift key, value redacted for security).
- **Host:** `z170n` (`192.168.1.100`), port **8890**.
- **Systemd unit:** `raphael-rvc.service`.

### Orchestration Layer

The orchestration layer on `pi4-worker-01` (`192.168.1.60`) ties the pipeline together:

- **Opener playback:** Pre-recorded openers served from `/static/openers/` at **0 ms** latency, followed by a **380 ms** cadence pause.
- **Body text capping:** The spoken body is limited to the first 2 declarative sentences (up to 260 characters) to minimize synthesis time.
- **Parallel fetch:** The body synthesis request fires in parallel while the opener audio plays, hiding Kokoro's ~1.7 s latency behind the opener duration.
- **Whisper `word_end` trimming:** Used to align and trim silence at word boundaries for clean output.

## Deployment & Wiring

### Ansible Playbooks

The primary deployment playbook is `homelab-iac/playbooks/deploy-orin-multimodal.yml`. It:

1. Installs Kokoro dependencies on `orin-nano`.
2. Verifies voice model files exist on disk (health check returns `{"status": "ok", "voice_loaded": true}`).
3. Exposes a `/v1/...` API endpoint on port 8880.

### Systemd Units

| Unit | Host | Purpose |
|------|------|---------|
| `raphael-tts.service` | `orin-nano` | Kokoro TTS engine |
| `raphael-rvc.service` | `z170n` | RVC voice conversion |
| `llama-server.service` | `z170n` | LLM inference (co-resident) |

### Data Flow

1. **Input text** arrives at the orchestration layer (`pi4-worker-01`).
2. **Opener audio** plays instantly from pre-cached static files.
3. **Body text** (capped to 260 chars) is sent to `orin-nano:8880` for Kokoro prosody synthesis → 24 kHz WAV.
4. The WAV is forwarded to `z170n:8890` for RVC voice conversion, transforming the generic Kokoro voice into the custom `great_sage_en` voice profile.
5. The final audio is returned to the caller.

### Recent Changes (from Git)

Recent commits have focused on **hardening and refactoring** rather than voice pipeline changes:

- **Tool safety invariant** synced with `harness_policy.MUTATING_TOOLS` — ensures the voice pipeline's tool calls respect mutation boundaries.
- **4-phase state machine** extracted (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`) — the orchestration layer now follows a strict state machine for reliability.
- **RAG sync** updates (`sync_rag`, Qdrant) ensure voice-related documentation stays indexed for retrieval.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | The core capability — converts written text into spoken audio. Kokoro handles this on `orin-nano`. |
| **STT** | Speech-to-Text | The inverse of TTS. Whisper handles STT in the homelab; `word_end` trimming aligns STT output. |
| **RVC** | Retrieval-based Voice Conversion | Transforms a base TTS voice into a target voice using a trained model + index. Hop 2 of the pipeline. |
| **IVF** | Inverted File Index | The indexing structure used by RVC (`IVF298`) to efficiently find matching voice features during conversion. |
| **WAV** | Waveform Audio File Format | The uncompressed audio format used between hops (24 kHz mono). |
| **VRAM** | Video RAM | GPU memory. RVC and llama-server share ~10.5 GiB of 11 GiB VRAM on `z170n` — tight headroom. |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform. RVC runs on `cuda:0` with half-precision (`is_half=True`). |
| **IaC** | Infrastructure as Code | Ansible playbooks (e.g., `deploy-orin-multimodal.yml`) define the entire voice stack declaratively. |
| **LLM** | Large Language Model | The text generation model (`llama-server`) that produces the text the voice pipeline then speaks. |
| **RAG** | Retrieval-Augmented Generation | The system that indexes and retrieves documentation. Recent commits sync voice docs into RAG. |
| **KV-cache** | Key-Value Cache | GPU memory used by llama-server to store attention keys/values (`--ctx-size 8192`). Competes with RVC for VR

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 06:00 AM EST.*
