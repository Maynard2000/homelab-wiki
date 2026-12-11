# Voice Optimization Playbooks

## Overview

The homelab's voice pipeline is a multi-hop, latency-optimized chain that converts text into a natural-sounding spoken response. Rather than a single monolithic service, the architecture splits work across three machines — each handling one stage of the pipeline — orchestrated by Ansible playbooks and kept alive by dedicated systemd units.

## Pipeline Architecture at a Glance

| Node | Role | Key Ports |
|------|------|-----------|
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
- **Runtime:** CUDA GPU (`cuda:0`, `is_half=True`, CUDA graph capture disabled).
- **VRAM co-residency:** Shares GPU with `llama-server.service` (`--ctx-size 8192`) at ~10,485 / 11,264 MiB VRAM (~0.4 GiB headroom).
- **Host:** `z170n` (`192.168.1.100`), port **8890**.
- **Systemd unit:** `raphael-rvc.service`.

### Audio Opener & Cadence

- Pre-recorded openers are served from `/static/openers/` with **0 ms** latency.
- A **380 ms** cadence pause separates the opener from the spoken body.
- The spoken body is capped to the first 2 declarative sentences (up to 260 characters) and fetched **in parallel** while the opener plays.
- Whisper `word_end` trimming is used for STT alignment on the input side.

## Deployment & Wiring

### Playbooks

| Playbook | Target | Purpose |
|----------|--------|---------|
| `deploy-orin-multimodal.yml` | `orin-nano` | Deploy Kokoro TTS + voice model verification |
| `deploy_raphael_train_z170n.yml` | `z170n` | Deploy RVC voice conversion service |

### Systemd Units

- **`raphael-tts.service`** — Runs Kokoro-82M on `orin-nano:8880`. Restarts on failure.
- **`raphael-rvc.service`** — Runs RVC v2 on `z170n:8890`. Co-managed with `llama-server.service` on the same GPU.

### Data Flow

1. A text request arrives at the orchestration layer.
2. The opener audio is served instantly from static files.
3. The text body is sent to **Kokoro** (`orin-nano:8880`) for base prosody synthesis → raw WAV.
4. The WAV is forwarded to **RVC** (`z170n:8890`) for neural voice conversion → final styled audio.
5. The opener and converted body are stitched client-side with the 380 ms cadence pause.

### Health & Watchdog

The multimodal deploy playbook includes a health-check endpoint that returns `{"status": "ok", "voice_loaded": <bool>}`, confirming the voice model file exists on disk. Systemd's `Restart=always` policy acts as the background watchdog — no separate monitoring daemon is needed.

## What Changed (Pruning Notes)

The previous wiki page described a simpler two-service setup (Kokoro on 8080/8443, Web API on 5000). The canonical pipeline now has:

- **Kokoro moved to port 8880** (not 8080/8443).
- **A new RVC hop on `z170n:8890`** for neural voice conversion — this is the biggest architectural addition.
- **The standalone "Web API" on `pi4-worker-01:5000`** is no longer referenced in canonical sources and has been removed from this page.
- **Playbook paths updated** to reflect the actual multimodal deploy file.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Full Name | Why It Matters Here |
|------|-----------|---------------------|
| **TTS** | Text-to-Speech | The core capability — converting written text into spoken audio. Kokoro handles this. |
| **STT** | Speech-to-Text | The inverse pipeline; Whisper `word_end` trimming is used for input alignment. |
| **RVC** | Retrieval-based Voice Conversion | A neural model that transforms a base voice into a target voice timbre. Hop 2 of the pipeline. |
| **WAV** | Waveform Audio File Format | The raw, uncompressed audio format produced between hops. |
| **VRAM** | Video RAM | GPU memory. RVC and llama-server share ~10.5 GiB of 11 GiB VRAM — tight budget. |
| **OOM** | Out of Memory | When VRAM or RAM is exhausted. Co-residency on GPU makes OOM a real risk. |
| **IVF** | Inverted File Index | The index structure in RVC (`IVF298`) used for efficient audio feature retrieval. |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform. RVC runs on `cuda:0`. |
| **Hz / kHz** | Hertz / kilohertz | Sample rate. Kokoro outputs 24 kHz; RVC operates at 40 kHz. Higher = more fidelity. |
| **IaC** | Infrastructure as Code | Ansible playbooks define all deployments — no manual server setup. |
| **GPU** | Graphics Processing Unit | The hardware accelerating both TTS synthesis and voice conversion. |
| **API** | Application Programming Interface | The HTTP interface each service exposes for requests. |
| **MiB** | Mebibyte | Binary megabyte (1024-based). Used to measure VRAM consumption. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 11:35 PM EST.*
