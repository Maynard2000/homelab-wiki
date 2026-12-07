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
| **Family Pi** | `family-pi` | `192.168.1.x` | Raspberry Pi 5 (8 GB) + USB SSD | Docker Compose services, stateful databases (PostgreSQL/Immich, SQLite metadata) |

---

## What Each Service Does in Plain English

### Control Plane (`ai-master`)

The brain that routes everything. A custom Python application (`~/lab-runner/web.py`) runs as a FastAPI/Uvicorn server on port `8090`. It never loads model weights itself. Instead it maintains a tool registry, manages conversation state, and dispatches requests to the appropriate inference tier. It also serves as the Ansible controller node and holds the Git workspace at `/home/maynard/homelab-iac`.

### Tier-0: Sensory & Memory Hub (`orin-nano`)

This node handles all non-text I/O:

| Service | Port | What It Does |
|:---|:---|:---|
| **STT** | `:8001` | Transcribes voice audio using `faster-whisper` (`small.en` model) with a custom homelab vocabulary prompt for accurate technical term recognition. |
| **TTS** | `:8880` | Synthesizes speech using `Kokoro-82M` with a fitted "Great Sage crystalline stereo DSP" profile for distinctive voice output. |
| **RAG** | `:8002` / `:6333` | Provides semantic search over indexed documents using `FastEmbed` (`BAAI/bge-small-en-v1.5`) embeddings stored in a `Qdrant` vector database on NVMe. |
| **Mapper** | `:8003` | Spatial topology mapping service. |

### Tier-1: Fast Tactician (`z170n`)

Runs `Qwen2.5-Coder-14B-Instruct` via `llama-server` on port `8080` with a 24,576-token context window and `q8_0` KV cache quantization. This is the default path for rapid coding tasks, tool-calling loops, log compression, and scouting code slices. The GTX 1080 Ti's 11 GB VRAM at ~484 GB/s bandwidth delivers high token throughput for everyday queries.

### Tier-2: Deep Strategist (`agx-orin`)

Runs `Qwen2.5-32B-Instruct` via `llama-server` on port `8080` with Flash Attention enabled and `--parallel 1`. This handles complex architecture decisions, root-cause diagnostics, and multi-file code surgery. An on-demand `Qwen2.5-VL-7B` vision model runs on port `8082` via a systemd socket for image analysis when needed.

### Edge & Gateway (`pihole`)

The Raspberry Pi handles DNS resolution via Pi-hole (with `pihole-FTL`), DHCP, and TFTP/PXE boot services. Caddy acts as the reverse proxy, and Tailscale Serve provides the HTTPS gateway for trusted mobile PWA access with microphone permissions.

---

## How It Is Deployed & Wired Together

### Configuration & Environment

All service endpoints are defined in `config.py` using environment variables with sensible defaults:

| Variable | Default Value | Purpose |
|:---|:---|:---|
| `LLM_HOST` / `LLM_PORT` | `127.0.0.1:8080` | Local LLM endpoint |
| `ORIN_NANO_HOST` | `192.168.1.116` | Tier-0 sensory hub |
| `Z170N_LLM_URL` | `http://192.168.1.103:8080/v1` | Tier-1 fast inference |
| `ORIN_LLM_URL` | `http://{ORIN_HOST}:8080/v1` | Tier-2 deep reasoning |
| `STT_URL` | `http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions` | Voice transcription |
| `TTS_URL` | `http://{ORIN_NANO_HOST}:8880/v1/audio/speech` | Speech synthesis |
| `RAG_URL` | `http://{ORIN_NANO_HOST}:8002` | Semantic search |
| `VISION_URL` | `http://{ORIN_HOST}:8082/v1/chat/completions` | Vision analysis |
| `ROUTER_URL` | `http://{ORIN_NANO_HOST}:8085/v1` | Router service |
| `MAPPER_URL` | `http://{ORIN_NANO_HOST}:8003` | Spatial topology |

Per operator directive **DIR-006**, IP addresses and ports are referenced as inventory variables, never hardcoded literals.

### Request Flow

1. **Input Ingestion:** Prompts arrive via the web UI (`raphael.home`) as text, images, or voice audio. Voice audio is forwarded asynchronously to `orin-nano:8001` for transcription.
2. **Tier Selection (`_get_active_llm`):** The control plane selects Tier-1 (`z170n`) as the default for fast tool-calling loops, escalating to Tier-2 (`agx-orin`) for complex planning and multi-file code surgery.
3. **Response Delivery:** The selected tier's response flows back through the control plane for state management and delivery to the user.

### Deployment Methodology

All worker node deployments are performed exclusively through Ansible playbooks in `homelab-iac`, verified with `--check --diff` before apply (per directive **DIR-007**). Worker Pis boot via PXE from `pihole-pi` with no SD cards required (per directive **DIR-003**). The VLAN toggle on the core switch remains OFF so all cluster nodes communicate freely at Layer 2 (per directive **DIR-004**).

### Storage Architecture

Stateful databases (PostgreSQL/Immich, SQLite metadata) stay on local USB SSDs attached to `family-pi` (per directive **DIR-001**). Bulk media and objects are stored on the SeaweedFS S3/Filer endpoint (per directive **DIR-002**), with a planned 10G SFP+ node serving as Master/Filer/Volume/S3 and diskless workers as volume nodes.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 01:21 PM EST.*
