# Voice Optimization Playbooks

## Overview

The homelab's voice pipeline is a multi-hop, latency-optimized chain that converts text into a natural-sounding spoken response. Rather than a single monolithic service, the architecture splits work across three machines — each handling one stage of the pipeline — orchestrated by Ansible playbooks and kept alive by dedicated systemd units.

## Pipeline Architecture at a Glance

| Node | Role | Key Port |
|------|------|----------|
| `orin-nano` (`192.168.1.50`) | Base prosody synthesis (TTS) | 8880 |
| `z170n` (`192.168.1.100`) | Neural voice conversion (RVC) | 8890 |
| `pi4-worker-01` (`192.168.1.60`) | Web API / orchestration | 5000 |

> **Note:** The existing wiki page listed Kokoro on port 8080/8443 and a separate Web API on port 5000. Canonical sources confirm Kokoro now runs on **port 8880** on `orin-nano`, and a second hop — **RVC voice conversion on port 8890** on `z170n` — has been added. The stale port references (8080, 8443) and the standalone "Web API" description are **pruned** as outdated.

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
- **Runtime:** CUDA GPU (`cuda:0`, `is_half=True`, CUDA graph capture disabled) co-resident with `llama-server.service` (`--ctx-size 8192`) at ~10,485 / 11,264 MiB VRAM (~0.4 GiB headroom).
- **Host:** `z170n` (`192.168.1.100`), port **8890**.
- **Systemd unit:** `raphael-rvc.service`.

### Orchestration Layer

The orchestration layer on `pi4-worker-01` (`192.168.1.60`) handles request sequencing and latency hiding:

- **Opener playback:** Pre-recorded openers are served from `/static/openers/` at **0 ms** latency, followed by a **380 ms** cadence pause.
- **Body text capping:** The spoken body is capped to the first 2 declarative sentences (up to 260 characters) and fetched in parallel while the opener plays.
- **Whisper `word_end` trimming:** Used to align and trim audio boundaries for clean concatenation.

## Data Flow

```
User Request
  → pi4-worker-01:5000 (orchestrator)
    → plays opener (0 ms) + 380 ms pause
    → in parallel: sends body text to orin-nano:8880 (Kokoro TTS)
      → 24 kHz WAV returned
    → WAV forwarded to z170n:8890 (RVC voice conversion)
      → styled 40 kHz WAV returned
    → concatenated & streamed to client
```

## Deployment & Wiring

| Component | Playbook / Unit | Host |
|-----------|----------------|------|
| Kokoro TTS | `deploy-orin-multimodal.yml` / `raphael-tts.service` | `orin-nano` (`192.168.1.50`) |
| RVC Conversion | `raphael-rvc.service` | `z170n` (`192.168.1.100`) |
| Orchestrator | Web API on port 5000 | `pi4-worker-01` (`192.168.1.60`) |

- **Ansible playbooks** in `homelab-iac/playbooks/` handle provisioning, model file verification, and systemd unit registration.
- **VRAM co-residency:** RVC shares GPU memory with `llama-server.service` on `z170n`. The ~0.4 GiB headroom is monitored; if LLM context size grows, RVC may need migration or quantization.
- **Recent hardening commits** (`dac8ccd`) added 2-stage stall abort and ticket dedup logic, ensuring the watchdog can detect and recover from hung voice synthesis requests.

## Latency Budget

| Stage | Target Latency |
|-------|---------------|
| Opener playback | 0 ms (pre-cached) |
| Cadence pause | 380 ms |
| Kokoro synthesis | ~1.7 s |
| RVC conversion | GPU-bound (varies) |

The parallel fetch strategy means the user hears the opener immediately while the heavier synthesis hops execute concurrently, masking most of the ~1.7 s+ pipeline latency behind natural speech cadence.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | The core capability — converts written text into audible speech. Kokoro-82M is the TTS engine. |
| **STT** | Speech-to-Text | The inverse pipeline (Whisper/faster-whisper). Referenced for `word_end` trimming alignment. |
| **RVC** | Retrieval-based Voice Conversion | Takes generic TTS output and restyles it into a target voice (the "Great Sage" persona) using a trained model + index. |
| **IVF** | Inverted File Index | The indexing structure inside RVC (IVF298 = 298 clusters) that speeds up voice similarity retrieval during conversion. |
| **WAV** | Waveform Audio File Format | The uncompressed audio container used between hops (24 kHz from Kokoro, 40 kHz after RVC). |
| **VRAM** | Video RAM | GPU memory. RVC and llama-server co-reside on `z170n`'s GPU with tight ~0.4 GiB headroom. |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform. RVC runs on `cuda:0` with half-precision (`is_half=True`). |
| **IaC** | Infrastructure as Code | Ansible playbooks (`deploy-orin-multimodal.yml`) define and deploy the voice services reproducibly. |
| **KV-cache** | Key-Value Cache | GPU memory used by `llama-server` for attention context (`--ctx-size 8192`). Competes with RVC for VRAM. |
| **MoE** | Mixture of Experts | Not directly used here, but relevant to understanding why LLM VRAM footprint constrains co-located services. |
| **OOM** | Out of Memory | The risk when RVC + llama-server exceed GPU VRAM. The ~0.4 GiB headroom is the

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 06:33 PM EST.*
