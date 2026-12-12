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
- **Deployment:** Configured via Ansible playbook `deploy-orin-multimodal.yml`, which also verifies voice model presence at runtime (`voice_loaded` health check).

### Hop 2 — Neural Voice Conversion (`z170n:8890`)

- **Service:** `raphael-rvc.service` (systemd)
- **Model:** Custom RVC v2 — `great_sage_en.pth` + `great_sage_en.index`
- **Index config:** `IVF298`, 40 kHz output
- **Training:** 400 epochs on 68 verified Mallorie Rodak English dub clips
- **Parameters:** `F0_UP_KEY` (pitch shift, value redacted)
- **Runtime:** CUDA GPU (`cuda:0`, `is_half=True`, CUDA graph capture disabled)
- **Co-residency:** Runs alongside `llama-server.service` (`--ctx-size 8192`) on the same GPU at ~10,485 / 11,264 MiB VRAM (~0.4 GiB headroom)

---

## How It Is Wired Together

### Ports & Endpoints

| Service | Host | Port |
|---------|------|------|
| Kokoro TTS | `orin-nano` (`192.168.1.200`) | `8880` |
| RVC v2 | `z170n` (`192.168.1.100`) | `8890` |

### Data Flow

1. **Dashboard** requests speech → fetches opener from `/static/openers/` (instant).
2. **Simultaneously**, the body text (≤260 chars) is POSTed to `orin-nano:8880` for Kokoro synthesis.
3. The 24 kHz WAV from Kokoro is forwarded to `z170n:8890` for RVC voice conversion.
4. The converted 40 kHz audio blob is returned to the browser and queued for playback after the opener + 380 ms pause.

### Deployment & Automation

- **Orin Nano TTS:** Deployed via the Ansible playbook `homelab-iac/playbooks/deploy-orin-multimodal.yml`. The playbook includes a health-check endpoint that returns `{"status": "ok", "voice_loaded": <bool>}` to confirm the Kokoro voice model is present on disk.
- **RVC on z170n:** Managed as `raphael-rvc.service`. The service shares GPU resources with `llama-server.service`, requiring careful VRAM budgeting. CUDA graph capture is explicitly disabled to avoid conflicts.
- **RAG sync:** Recent commits (`aafa184`, `dfe0085`) ensure that voice pipeline documentation and OtterWiki content are synced to Qdrant on every commit, keeping the knowledge base current.

### VRAM Budget on `z170n`

The GPU on `z170n` runs two services simultaneously:

- `llama-server.service` with `--ctx-size 8192`
- `raphael-rvc.service` with `is_half=True`

Combined usage sits at approximately **10,485 MiB out of 11,264 MiB** available, leaving roughly **0.4 GiB** of headroom. This tight margin means no additional GPU workloads should be added to this node without first auditing VRAM consumption.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | The core capability — converting text into spoken audio across the pipeline. |
| **STT** | Speech-to-Text | The inverse operation; referenced in the wiki planner alongside TTS as a paired voice service. |
| **RVC** | Retrieval-based Voice Conversion | A neural model that transforms one voice's timbre into another while preserving prosody. Used in Hop 2. |
| **IVF** | Inverted File (index) | The search index structure (`IVF298`) used by RVC to efficiently match and convert voice features. |
| **WAV** | Waveform Audio File Format | The uncompressed audio container used for intermediate pipeline outputs. |
| **VRAM** | Video RAM | Memory on the GPU; the tight budget on `z170n` constrains what can co-run. |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform; both RVC and llama-server rely on it. |
| **F0** | Fundamental Frequency (pitch) | `F0_UP_KEY` shifts the pitch of the converted voice to match the target. |
| **MoE** | Mixture of Experts | Not used in this service, but relevant to the broader homelab LLM stack on `z170n`. |
| **IaC** | Infrastructure as Code | The Ansible playbooks (e.g., `deploy-orin-multimodal.yml`) that provision and configure these services reproducibly. |
| **RAG** | Retrieval-Augmented Generation | The knowledge-sync mechanism that keeps voice pipeline docs indexed in Qdrant for retrieval. |
| **AST** | Abstract Syntax Tree | Referenced in the wiki planner's companion service (repo mapper); not directly used in voice synthesis. |
| **systemd** | System and Service Manager | Linux init system that manages `raphael-tts.service` and `raphael-rvc.service` as persistent units. |
| **Ansible** | (tool name) | The automation engine that runs YAML playbooks to deploy and health-check services across nodes. |
| **Qdrant** | (product name) | A vector database that stores embeddings for RAG retrieval; synced on every commit. |
| **Cadence pause** | — | The

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 05:55 AM EST.*
