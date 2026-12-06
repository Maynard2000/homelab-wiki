# Homelab Goals & 3-Tier Architecture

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

| Tier / Role | Hostname | Hardware | Key Services & Ports |
|:---|:---|:---|:---|
| **Control Plane** | `ai-master` | Intel Core i5-8500T, 16 GB RAM (Lenovo ThinkCentre M720q) | FastAPI/Uvicorn harness (`:8090`), tool registry, Ansible controller, Git workspace |
| **Tier-0: Sensory & Memory Hub** | `orin-nano` | NVIDIA Jetson Orin Nano (16 GB Unified RAM, MAXN, NVMe) | STT `:8001`, TTS `:8880`, RAG `:8002`/`:6333`, Mapper `:8003` |
| **Tier-1: Fast Tactician** | `z170n` | Intel i7-6700K, 16 GB RAM, GTX 1080 Ti (11 GB VRAM, ~484 GB/s) | `Qwen2.5-Coder-14B-Instruct` via `llama-server` (`:8080`, 24,576 ctx, q8_0 KV cache) |
| **Tier-2: Deep Strategist** | `agx-orin` | NVIDIA Jetson AGX Orin (32 GB Unified RAM) | `Qwen2.5-32B-Instruct` via `llama-server` (`:8080`, Flash Attention, `--parallel 1`); Vision `Qwen2.5-VL-7B` on-demand (`:8082`) |
| **Edge & Gateway** | `pihole` | Raspberry Pi 4/5 | Pi-hole DNS/DHCP/TFTP/PXE, Caddy reverse proxy, `cloudflared` tunnel |
| **Edge Workers** | `family-pi`, `pi4-worker-01`, `sandbox-pi` | Raspberry Pi 4/5 | Lightweight edge workers, Docker containers, PXE-booted diskless nodes |

---

## What Each Service Does in Plain English

### Control Plane — `ai-master`

The brain that routes everything. A custom Python/FastAPI application (`~/lab-runner/web.py`) listens on port **8090** and serves as the single entry point for all user interactions. It never loads model weights itself. Instead, it selects the appropriate inference tier based on query complexity, manages tool registries, and executes Ansible playbooks for infrastructure changes. The Git workspace at `/home/maynard/homelab-iac` holds all declarative infrastructure definitions.

### Tier-0: Sensory & Memory Hub — `orin-nano`

The sensory nervous system. This Jetson Orin Nano runs four distinct services:

| Service | Port | Function |
|:---|:---|:---|
| **STT** | `:8001` | `faster-whisper` (`small.en` model) with a custom homelab vocabulary prompt for accurate transcription of technical terms |
| **TTS** | `:8880` | `Kokoro-82M` speech synthesis with a fitted "Great Sage crystalline stereo DSP" profile |
| **RAG** | `:8002` / `:6333` | `FastEmbed` (`BAAI/bge-small-en-v1.5`) embeddings + `Qdrant` vector database on NVMe for semantic search |
| **Mapper** | `:8003` | Spatial topology mapping service |

### Tier-1: Fast Tactician — `z170n`

The quick-response worker. A GTX 1080 Ti with 11 GB VRAM and ~484 GB/s bandwidth runs `Qwen2.5-Coder-14B-Instruct` via `llama-server` on port **8080** with a 24,576-token context window and q8_0 KV cache quantization. This handles rapid coding tasks, tool-calling loops, log compression, and scouting code slices—anything that needs speed over depth.

### Tier-2: Deep Strategist — `agx-orin`

The deep thinker. The Jetson AGX Orin with 32 GB unified RAM runs `Qwen2.5-32B-Instruct` via `llama-server` on port **8080** with Flash Attention enabled and `--parallel 1`. This handles complex architecture decisions, root-cause diagnostics, and multi-file code surgery. An on-demand vision model (`Qwen2.5-VL-7B`) is available on port **8082** via systemd socket activation.

### Edge & Gateway — `pihole`

The network foundation. A Raspberry Pi runs Pi-hole for DNS/DHCP with TFTP/PXE boot support, Caddy as a reverse proxy, and `cloudflared` for secure tunneling. Worker Pis boot via PXE from this node with no SD cards required (per directive DIR-003).

---

## How It Is Deployed & Wired Together

### Request Flow

1. **Input arrives** via the web UI (`raphael.home`) as text, images, or voice audio.
2. **Voice transcription** is forwarded asynchronously to `orin-nano:8001` (`faster-whisper`).
3. **Tier selection** (`_get_active_llm`) routes to Tier-1 (`z170n`) for fast tool loops or Tier-2 (`agx-orin`) for complex reasoning.
4. **RAG context** is retrieved from `orin-nano:8002` (Qdrant) when semantic search is needed.
5. **Response** is synthesized via TTS at `orin-nano:8880` if voice output is requested.

### Configuration & Environment

All service endpoints are defined as environment variables in `config.py`, loaded from a `.env` file. Key variables include:

| Variable | Default | Purpose |
|:---|:---|:---|
| `LLM_HOST` / `LLM_PORT` | `127.0.0.1:8080` | Primary LLM endpoint |
| `ORIN_HOST` | `192.168.1.128` | AGX Orin (Tier-2) |
| `ORIN_NANO_HOST` | `192.168.1.116` | Orin Nano (Tier-0) |
| `Z170N_LLM_URL` | `http://192.168.1.103:8080/v1` | Tier-1 fast inference |
| `STT_URL` | `http://192.168.1.116:8001/v1/audio/transcriptions` | Speech-to-text |
| `TTS_URL` | `http://192.168.1.116:8880/v1/audio/speech` | Text-to-speech |
| `RAG_URL` | `http://192.168.1.116:8002` | Semantic search |
| `VISION_URL` | `http://192.168.1.128:8082/v1/chat/completions` | Vision model |

### Infrastructure as Code

All worker deployments are performed exclusively through Ansible playbooks in `homelab-iac`, verified with `--check --diff` before apply (per directive DIR-007). IP addresses and ports are referenced as inventory variables, never hardcoded literals (DIR-006). The VLAN toggle on the core switch remains OFF so all cluster nodes communicate freely at Layer 2 (DIR-004).

### Storage Architecture

Stateful databases (PostgreSQL/Immich, SQLite metadata) stay on local USB SSDs attached to `family-pi` (DIR-001). Bulk media and objects are stored on the SeaweedFS S3/Filer endpoint (DIR-002). The SeaweedFS NAS project is planned on a 10G SFP+ node with diskless workers as volume nodes.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 20:12 UTC.*
