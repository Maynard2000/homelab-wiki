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
- **Deployment:** Configured via Ansible playbook `deploy-orin-multimodal.yml`, which also verifies voice model presence on disk (`voice_loaded` health check)

### Hop 2 — Neural Voice Conversion (`z170n:8890`)

- **Service:** `raphael-rvc.service` (systemd)
- **Model:** Custom RVC v2 — `great_sage_en.pth` + `great_sage_en.index`
- **Training:** IVF298 index, 40 kHz, 400 epochs on 68 verified Mallorie Rodak English dub clips
- **Parameters:** `F0_UP_KEY` (pitch shift, value redacted)
- **Runtime:** CUDA GPU (`cuda:0`, `is_half=True`, CUDA graph capture disabled)
- **VRAM co-residency:** Shares GPU with `llama-server.service` (`--ctx-size 8192`) at ~10,485 / 11,264 MiB VRAM (~0.4 GiB headroom)

---

## How It Is Wired Together

### Ports & Endpoints

| Service | Host | Port |
|---------|------|------|
| Kokoro TTS | `orin-nano` (`192.168.1.200`) | `8880` |
| RVC v2 | `z170n` (`192.168.1.100`) | `8890` |

### Data Flow

1. Dashboard triggers a speech request → fetches opener from `/static/openers/` (instant).
2. In parallel, the body text is sent to `orin-nano:8880` for Kokoro-82M prosody synthesis → returns 24 kHz WAV.
3. The WAV blob is forwarded to `z170n:8890` for RVC v2 voice conversion → returns the final styled audio.
4. Browser plays opener → 380 ms pause → converted body audio sequentially.

### Deployment & Configuration

- **Orin Nano TTS:** Deployed via Ansible playbook `homelab-iac/playbooks/deploy-orin-multimodal.yml`. The playbook sets up the Kokoro model, configures `raphael-tts.service`, and includes a health-check endpoint that reports `status: "ok"` and `voice_loaded` (checks model file existence on disk).
- **RVC v2 on z170n:** Managed as `raphael-rvc.service`. The service runs with half-precision inference (`is_half=True`) and CUDA graph capture disabled to maintain stability while co-resident with the LLM inference server.
- **RAG sync integration:** Recent commits (`aafa184`, `dfe0085`) added OtterWiki pages to `sync_rag` and Qdrant vector store sync on every commit, ensuring voice pipeline documentation stays current in the knowledge base.

### VRAM Budget on `z170n`

The RVC service and `llama-server` share a single GPU. Current allocation:

- `llama-server` (`--ctx-size 8192`): ~10,485 MiB
- `raphael-rvc`: remainder up to ~11,264 MiB total
- **Headroom:** ~0.4 GiB — tight but stable with CUDA graphs disabled

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | Converts written text into spoken audio — the core function of Hop 1 |
| **STT** | Speech-to-Text | The inverse pipeline (Whisper-based); referenced in wiki planner alongside TTS |
| **RVC** | Retrieval-based Voice Conversion | Neural model that transforms one voice's timbre into another while preserving prosody |
| **IVF** | Inverted File (index) | Data structure used by RVC's `.index` file to accelerate voice similarity retrieval during conversion |
| **WAV** | Waveform Audio File Format | Uncompressed audio container used for intermediate pipeline output |
| **VRAM** | Video RAM | GPU memory; critically constrained on `z170n` where RVC and LLM share one card |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform; both RVC and llama-server rely on it |
| **F0** | Fundamental Frequency (pitch) | `F0_UP_KEY` shifts the pitch of converted audio to match the target voice |
| **MoE** | Mixture of Experts | Architecture pattern (not used here, but relevant to Kokoro's model family research) |
| **RAG** | Retrieval-Augmented Generation | Knowledge sync pipeline that indexes wiki docs (including voice pipeline docs) into Qdrant for semantic search |
| **KV-cache** | Key-Value Cache | GPU memory used by `llama-server` to store attention keys/values; contributes to the ~10 GiB VRAM footprint |
| **OOM** | Out of Memory | The primary risk on `z170n` — only ~0.4 GiB headroom means any VRAM spike can crash both services |
| **TTL** | Time to Live | Relevant to cached audio blobs; expired blobs must be re-synthesized |
| **systemd** | System and Service Manager | Linux init system managing `raphael-tts.service` and `raphael-rvc.service` as persistent daemons |
| **Ansible** | (tool name) | IaC automation tool; `deploy-orin-multimodal.yml` playbook provisions the Orin Nano TTS stack |
| **IaC** | Infrastructure as Code | The practice of defining server configs in version-controlled playbooks (Ansible) rather than manual setup |
| **Qdrant** | (product name) |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 09:40 AM EST.*
