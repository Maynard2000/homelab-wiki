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
- **Deployment:** Configured via the `deploy-orin-multimodal.yml` Ansible playbook, which also verifies the voice model is loaded on disk (`voice_loaded` health check).

### Hop 2 — Neural Voice Conversion (`z170n:8890`)

- **Service:** `raphael-rvc.service` (systemd)
- **Model:** Custom RVC v2 — `great_sage_en.pth` + `great_sage_en.index`
- **Training:** IVF298 index, 40 kHz, 400 epochs on 68 verified Mallorie Rodak English dub clips
- **Runtime:** CUDA GPU (`cuda:0`, `is_half=True`, CUDA graph capture disabled)
- **Co-residency:** Shares GPU with `llama-server.service` (`--ctx-size 8192`) at ~10,485 / 11,264 MiB VRAM (~0.4 GiB headroom)
- **Parameters:** `F0_UP_KEY` (pitch shift key, value redacted for security)

---

## How It Is Wired Together

### Ports & Endpoints

| Service | Host & Port | Protocol |
|---------|-------------|----------|
| TTS (Kokoro) | `orin-nano` (`192.168.1.200`):8880 | HTTP POST |
| RVC v2 | `z170n` (`192.168.1.100`):8890 | HTTP POST |
| Static openers | Dashboard-served | HTTP GET |

### Data Flow

1. **Dashboard** triggers a voice event → fetches a pre-recorded opener from `/static/openers/` (0 ms).
2. **Simultaneously**, the dashboard sends the text body to `orin-nano:8880` for Kokoro prosody synthesis.
3. The 24 kHz WAV from Kokoro is forwarded to `z170n:8890` for RVC v2 voice conversion.
4. The converted audio blob is returned to the browser and queued for sequential playback after the opener finishes (with the 380 ms cadence pause).

### Deployment & Automation

- **Orin Nano TTS** is deployed via the Ansible playbook `homelab-iac/playbooks/deploy-orin-multimodal.yml`, which sets up the Kokoro model, registers `raphael-tts.service`, and exposes a health endpoint (`/v1/health`) that reports `status: "ok"` and `voice_loaded: true`.
- **RVC v2** runs as `raphael-rvc.service` on `z170n`, co-managed alongside `llama-server.service` under tight VRAM budgeting.
- **Wiki sync:** Recent commits (`aafa184`, `dfe0085`) ensure that voice-related documentation in OtterWiki is included in `sync_rag` and Qdrant vector store updates on every commit, keeping the knowledge base current.

### Recent Hardening & Refactors

- **Tool Safety Invariant** (`f29edaa`): The prompt-level safety policy is now synced with `harness_policy.MUTATING_TOOLS`, preventing accidental destructive operations during voice pipeline automation.
- **Watchdog & Tickets** (`dac8ccd`): A 2-stage stall abort mechanism with ticket deduplication and secret redaction ensures that hung synthesis jobs are detected and cleaned up without leaking credentials.
- **Harness State Machine** (`3b90bcc`): The automation harness now uses a 4-phase state machine (PLAN → VALIDATE → EXECUTE → UPDATE_STATE), providing clearer orchestration of multi-hop voice requests.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | Converts written text into spoken audio — the core function of Hop 1 (Kokoro). |
| **STT** | Speech-to-Text | The inverse of TTS; used elsewhere in the homelab for voice input (Whisper-based). |
| **RVC** | Retrieval-based Voice Conversion | A neural model that transforms one voice's timbre into another while preserving prosody — Hop 2's engine. |
| **IVF** | Inverted File (index) | A vector search index structure used by RVC to match phonetic features during conversion (`IVF298` = 298 clusters). |
| **WAV** | Waveform Audio File Format | Uncompressed audio container; the output format of both Kokoro and RVC hops. |
| **VRAM** | Video RAM | GPU memory; critically constrained here since RVC and llama-server share ~11 GiB on `z170n`. |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform; RVC runs on `cuda:0` for accelerated inference. |
| **F0** | Fundamental Frequency | The pitch of a voice signal; `F0_UP_KEY` shifts pitch during RVC conversion. |
| **KV-cache** | Key-Value Cache | GPU memory used by transformer models to store attention keys/values; relevant to VRAM budgeting with `llama-server`. |
| **IaC** | Infrastructure as Code | The Ansible playbooks (e.g., `deploy-orin-multimodal.yml`) that declaratively configure nodes. |
| **RAG** | Retrieval-Augmented Generation | The system that syncs wiki/docs into Qdrant so the LLM can reference up-to-date voice pipeline info. |
| **AST** | Abstract Syntax Tree | Used by the repo mapper to understand code structure; indirectly relevant to how voice tool configs are parsed. |
| **MoE** | Mixture of Experts | A model architecture where multiple sub-networks specialize; not directly used here but relevant to understanding

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 01:25 PM EST.*
