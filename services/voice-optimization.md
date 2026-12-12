# Voice Optimization Service

## Overview

The Voice Optimization Service delivers a **multi-hop speech synthesis pipeline** across the homelab. Rather than a single monolithic TTS server, audio passes through three distinct stages: an **opener** served instantly from pre-recorded static files, a **base prosody synthesis** hop on a Jetson Orin Nano using **Kokoro-82M**, and a **neural voice conversion** hop on a separate workstation using **RVC v2** to transform the output into a custom target voice. The front-end dashboard orchestrates playback by fetching synthesized audio blobs and playing them sequentially in the browser.

> **Note:** Earlier wiki revisions listed components (RabbitMQ, Kafka, Kubernetes, Jenkins, etc.) that do not appear in any canonical git files for this service. Those entries have been **removed** as stale.

---

## Installed & Configured Components

| Node | Role |
|------|------|
| `orin-nano` (`192.168.1.200`) | Base TTS synthesis (Kokoro-82M) |
| `z170n` (`192.168.1.100`) | Neural voice conversion (RVC v2) |
| Dashboard (browser) | Speech queue & sequential playback |

---

## The Three-Hop Voice Pipeline

### Hop 0 — Opener Playback (0 ms latency)

Pre-recorded audio openers are served from `/static/openers/` with **zero synthesis latency**. These are followed by a **380 ms cadence pause** before the body speech begins. The spoken body is capped to the **first 2 declarative sentences** (up to 260 characters) and is fetched **in parallel** while the opener plays, minimizing perceived delay.

### Hop 1 — Base Prosody Synthesis (`orin-nano:8880`)

- **Service:** `raphael-tts.service` (systemd)
- **Engine:** Kokoro-82M (82M parameters)
- **Voice profile:** `af_aoede`, `speed=0.94`
- **Output:** 24 kHz mono WAV
- **Latency:** ~1.7 s synthesis time
- **Deployment:** Configured via the Ansible playbook `deploy-orin-multimodal.yml`, which also validates that the voice model file exists on disk (`voice_loaded` health check).

### Hop 2 — Neural Voice Conversion (`z170n:8890`)

- **Service:** `raphael-rvc.service` (systemd)
- **Model:** Custom RVC v2 checkpoint `great_sage_en.pth` + retrieval index `great_sage_en.index`
- **Index config:** `IVF298` (298 inverted-file buckets), 40 kHz sample rate
- **Training:** 400 epochs on 68 verified Mallorie Rodak English dub clips
- **Parameters:** `F0_UP_KEY` (pitch-shift key, value redacted in canonical files)
- **Runtime:** CUDA GPU (`cuda:0`, `is_half=True` for FP16 inference, CUDA graph capture disabled)
- **VRAM co-residency:** Shares GPU with `llama-server.service` (`--ctx-size 8192`) at approximately **10,485 / 11,264 MiB** total VRAM usage (~0.4 GiB headroom)

---

## How It Is Wired Together

### Data Flow

1. **Dashboard** triggers speech generation, passing the text payload.
2. **Opener** is fetched instantly from `/static/openers/` and begins playing.
3. In parallel, the **body text** (capped to 2 sentences / 260 chars) is sent to `orin-nano:8880` for Kokoro-82M prosody synthesis.
4. The resulting 24 kHz WAV is forwarded to `z170n:8890` for RVC v2 voice conversion.
5. The converted audio blob is returned to the dashboard, which queues it after the opener + 380 ms pause.

### Ports & Services

| Service | Host | Port |
|---------|------|------|
| `raphael-tts.service` | `orin-nano` (`192.168.1.200`) | `8880` |
| `raphael-rvc.service` | `z170n` (`192.168.1.100`) | `8890` |

### Deployment & Configuration

- **Orin Nano TTS:** Deployed via the Ansible playbook `homelab-iac/playbooks/deploy-orin-multimodal.yml`. The playbook includes a health-check endpoint that returns `{"status": "ok", "voice_loaded": <bool>}` to confirm the Kokoro model is present on disk.
- **RVC on z170n:** Runs as `raphael-rvc.service` under systemd. The model uses a `.pth` checkpoint paired with a `.index` file for feature retrieval during inference. CUDA graph capture is explicitly disabled (likely for stability under VRAM pressure from co-located LLM inference).
- **VRAM budget management:** The RVC service and `llama-server.service` share the same GPU on `z170n`. Combined usage sits at ~10,485 MiB out of 11,264 MiB available, leaving roughly 0.4 GiB of headroom. This tight budget is why CUDA graph capture is disabled — graphs would require additional VRAM for pre-allocated buffers.

### Recent Changes (from Git history)

- **Harness state machine refactor:** The tool harness was refactored into a 4-phase state machine (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`), improving reliability of multi-step tool invocations that may trigger voice output.
- **RAG sync updates:** `sync_rag` now includes OtterWiki content and sends deleted document paths during incremental syncs, ensuring the voice pipeline's knowledge base stays current.
- **Watchdog hardening:** 2-stage stall abort logic and ticket deduplication prevent runaway synthesis loops.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | The core capability — converting text into spoken audio across multiple pipeline stages. |
| **STT** | Speech-to-Text | The inverse operation (Whisper-based), referenced in the broader voice service family. |
| **RVC** | Retrieval-based Voice Conversion | The neural model on `z170n` that transforms Kokoro's generic voice into the custom target voice using feature retrieval from a trained index. |
| **IVF** | Inverted File (index structure) | The `IVF298` index partitions the feature space into 298 buckets, enabling fast nearest-neighbor retrieval during voice conversion. |
| **VRAM** | Video RAM | The GPU memory budget is the tightest constraint — RVC and llama-server must coexist within ~11 GiB. |
| **FP16** | Float-16 (half-precision) | `is_half=True` enables FP16 inference, halving VRAM usage vs FP32 at minimal quality cost. |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU compute platform; the RVC service runs on `cuda:0`. |
| **WAV** | Waveform Audio File Format | The uncompressed audio container used between pipeline hops (24 kHz mono from Kokoro, 40 kHz after RVC). |
| **Ansible** | IT automation tool | Used to deploy and configure the TTS service on the Orin Nano via playbooks. |
| **systemd** | Linux service manager | Both `raphael-tts.service` and `raphael-rvc.service` are managed as systemd units for automatic restart and logging. |
| **Cadence pause** | — | The 380 ms silence between opener and body speech, mimicking natural speech

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 05:11 PM EST.*
