# Homelab Goals & 3-Tier Architecture — Deep Dive

## Overview

**Raphael** is a self-hosted, asymmetric, 3-tier AI homelab assistant and Infrastructure-as-Code orchestrator. Rather than running a single monolithic LLM on one machine, Raphael separates control-plane orchestration, sensory/memory I/O, fast tactical execution, and deep architectural reasoning across dedicated local hardware nodes. The entire stack runs 100% locally on the LAN and over Tailscale HTTPS—no cloud dependencies for inference, transcription, or semantic search.

The architecture promotes five core principles:

- **Zero memory & bandwidth contention** — heavy reasoning models, fast coding models, and real-time voice/embedding pipelines never compete for the same RAM or GPU memory.
- **Clean control plane** — the orchestrator runs only lightweight Python/FastAPI routing, tool registries, and state management; never heavy model weights or vector databases.
- **Reproducible IaC** — all worker services are provisioned declaratively via Ansible playbooks (`~/homelab-iac`) and inspected/committed to Git before execution.
- **Right-sized inference speed vs. depth** — everyday queries execute at high token rates on dedicated discrete VRAM, while complex planning escalates to a 32B reasoning model.
- **Local-first privacy & resilience** — voice transcription, speech synthesis, semantic RAG search, and LLM inference all remain on-premises.

---

## Node Roles & Hardware Topology

| Tier / Role | Hostname | IP | Hardware | Key Services & Ports |
|:---|:---|:---|:---|:---|
| **Control Plane** | `ai-master` | `192.168.1.102` | Intel Core i5-8500T, 16 GB RAM (Lenovo ThinkCentre M720q) | FastAPI/Uvicorn harness (`:8090`), tool registry, Ansible controller, Git workspace |
| **Tier-0: Sensory & Memory Hub** | `orin-nano` | `192.168.1.116` | NVIDIA Jetson Orin Nano (16 GB Unified RAM, MAXN, NVMe) | STT `:8001`, TTS `:8880`, RAG `:8002`/`:6333`, Mapper `:8003` |
| **Tier-1: Fast Tactician** | `z170n` | `192.168.1.103` | Intel i7-6700K, 16 GB RAM, GTX 1080 Ti (11 GB VRAM, ~484 GB/s) | `Qwen2.5-Coder-14B-Instruct` via `llama-server` (`:8080`, 24,576 ctx, q8_0 KV cache) |
| **Tier-2: Deep Strategist** | `agx-orin` | — | NVIDIA Jetson AGX Orin (32 GB Unified RAM) | `Qwen2.5-32B-Instruct` via `llama-server` (`:8080`, Flash Attention, `--parallel 1`); Vision `Qwen2.5-VL-7B` on-demand (`:8082`) |
| **Edge & Gateway** | `pihole` | `192.168.1.x` | Raspberry Pi 4/5 | Pi-hole DNS/DHCP/TFTP/PXE, Caddy reverse proxy, Tailscale Serve HTTPS gateway |
| **Sandbox** | `sandbox-pi` | `192.168.1.99` | Raspberry Pi | Ansible staging & smoke-test target |
| **Family Pi** | `family-pi` | `192.168.1.x` | Raspberry Pi 5 (8 GB) + USB SSD | Stateful databases (PostgreSQL/Immich), SeaweedFS S3/Filer endpoint |

---

## What Each Service Does (Plain English)

### Control Plane — `ai-master`

The brain that never touches a GPU. A custom Python/FastAPI application (`~/lab-runner/web.py`) listens on port **8090** and handles all request routing, tool registry lookups, and state management. When a prompt arrives—text, image, or voice—it decides which tier should handle it. It also serves as the Ansible controller node, executing playbooks from the Git workspace at `/home/maynard/homelab-iac`.

### Tier-0 — Sensory & Memory Hub (`orin-nano`)

This Jetson Orin Nano handles everything that isn't LLM inference:

| Service | Port | What It Does |
|:---|:---|:---|
| **STT** | `8001` | `faster-whisper` (`small.en` model) transcribes voice audio using a custom homelab vocabulary prompt for accurate technical term recognition. |
| **TTS** | `8880` | `Kokoro-82M` synthesizes speech with a fitted "Great Sage" crystalline stereo DSP profile. |
| **RAG** | `8002` / `6333` | `FastEmbed` (`BAAI/bge-small-en-v1.5`) generates embeddings; `Qdrant` vector DB on NVMe stores and retrieves semantic search results. |
| **Mapper** | `8003` | Spatial topology mapping service. |

### Tier-1 — Fast Tactician (`z170n`)

A dedicated discrete-GPU box running `Qwen2.5-Coder-14B-Instruct` via `llama-server` on port **8080** with 24,576 context length and q8_0 KV cache quantization. The GTX 1080 Ti's ~484 GB/s bandwidth delivers high token rates for rapid coding, tool-calling loops, log compression, and scouting code slices. This is the default inference path for everyday queries.

### Tier-2 — Deep Strategist (`agx-orin`)

The AGX Orin's 32 GB unified RAM accommodates `Qwen2.5-32B-Instruct` via `llama-server` on port **8080** with Flash Attention enabled and `--parallel 1`. This handles complex architecture decisions, root-cause diagnostics, and multi-file code surgery. An on-demand `Qwen2.5-VL-7B` vision model runs on port **8082** via a systemd socket for image analysis tasks.

---

## How It's Wired Together

### Request Flow

1. **Input arrives** at `ai-master:8090` via the web UI (`raphael.home`) as text, images, or voice audio.
2. **Voice** is forwarded asynchronously to `orin-nano:8001` for transcription.
3. **Tier selection** (`_get_active_llm`): default path routes to Tier-1 (`z170n:8080`) for fast tool-calling; complex tasks escalate to Tier-2 (`agx-orin:8080`).
4. **RAG lookups** hit `orin-nano:8002` for semantic context retrieval before inference.
5. **Responses** may be synthesized to speech via `orin-nano:8880` for voice output.

### Configuration & Environment

All service endpoints are defined as environment variables in `config.py`, loaded from `.env`:

| Variable | Default Target | Purpose |
|:---|:---|:---|
| `LLM_HOST` / `LLM_PORT` | `127.0.0.1:8080` | Primary LLM endpoint |
| `Z170N_LLM_URL` | `http://192.168.1.103:8080/v1` | Tier-1 fast inference |
| `ORIN_LLM_URL` | `http://192.168.1.128:8080/v1` | Tier-2 deep reasoning |
| `VISION_URL` | `http://192.168.1.128:8082/v1/chat/completions` | Vision model |
| `STT_URL` | `http://192.168.1.116:8001/v1/audio/transcriptions` | Speech-to-text |
| `TTS_URL` | `http://192.168.1.116:8880/v1/audio/speech` | Text-to-speech |
| `RAG_URL` | `http://192.168.1.116:8002` | Semantic search |
| `MAPPER_URL` | `http://192.168.1.116:8003` | Spatial topology |

### Deployment & Governance

- **Ansible playbooks** in `~/homelab-iac` provision all worker services declaratively. Deployments are verified with `--check --diff` before apply (DIR-007).
- **IP addresses and ports** are referenced as inventory variables, never hardcoded (DIR-006).
- **Worker Pis boot via PXE** from `pihole-pi` with no SD cards (DIR-003).
- **Stateful databases** stay on local USB SSDs on `family-pi` (DIR-001); bulk media uses SeaweedFS S3/Filer (DIR-002).
- **VLAN toggle remains OFF** so all cluster nodes communicate freely at Layer 2 (DIR-004).

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 11:55 PM EST.*
