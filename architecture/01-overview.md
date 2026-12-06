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

## What Each Service Does (Plain English)

### Control Plane — `ai-master`

The brain that never touches a GPU. A custom Python/FastAPI application (`~/lab-runner/web.py`) listens on port **8090** and handles all request routing, tool registry lookups, and state management. When a prompt arrives—text, image, or voice—it decides which tier should handle it. It also serves as the Ansible controller and Git workspace (`/home/maynard/homelab-iac`), meaning every infrastructure change is codified, reviewed, and deployed from this single node.

### Tier-0: Sensory & Memory Hub — `orin-nano`

This Jetson node handles everything that isn't raw LLM inference:

| Service | Port | What It Does |
|:---|:---|:---|
| **STT** (`faster-whisper small.en`) | `:8001` | Transcribes voice audio to text using a homelab-specific vocabulary prompt so technical terms are recognized correctly. |
| **TTS** (`Kokoro-82M` + DSP) | `:8880` | Synthesizes speech with a fitted "Great Sage crystalline stereo" DSP profile for distinctive voice output. |
| **RAG** (`FastEmbed` + `Qdrant`) | `:8002` / `:6333` | Embeds documents using `BAAI/bge-small-en-v1.5` and stores vectors in Qdrant on NVMe for semantic search. Port 6333 is the Qdrant native API; 8002 is the FastEmbed wrapper. |
| **Mapper** | `:8003` | Spatial topology mapping service. |

### Tier-1: Fast Tactician — `z170n`

A desktop-class machine with a GTX 1080 Ti (11 GB VRAM, ~484 GB/s bandwidth) running `Qwen2.5-Coder-14B-Instruct` via `llama-server` on port **8080** with a 24,576-token context window and `q8_0` KV cache quantization. This is the default path for rapid coding tasks, tool-calling loops, log compression, and scouting code slices—anything that needs speed over depth.

### Tier-2: Deep Strategist — `agx-orin`

The NVIDIA Jetson AGX Orin with 32 GB unified RAM runs `Qwen2.5-32B-Instruct` via `llama-server` on port **8080** with Flash Attention enabled and `--parallel 1`. This handles complex architecture decisions, root-cause diagnostics, and multi-file code surgery. An on-demand vision model (`Qwen2.5-VL-7B`) is available on port **8082** via a systemd socket activation pattern—spinning up only when image analysis is needed.

### Edge & Gateway — `pihole` and Workers

The Raspberry Pi gateway runs **Pi-hole** for DNS/DHCP with TFTP/PXE boot support (worker Pis boot with no SD cards), **Caddy** as a reverse proxy, and **`cloudflared`** for a Tailscale HTTPS tunnel enabling trusted mobile PWA access with microphone permissions. Edge workers (`family-pi`, `pi4-worker-01`, `sandbox-pi`) run lightweight Docker containers and serve as PXE-booted diskless nodes.

---

## How It's Wired Together

### Request Flow

1. **Input arrives** at `ai-master:8090` via the web UI (`raphael.home`). Voice audio is forwarded asynchronously to `orin-nano:8001` for transcription.
2. **Tier selection** (`_get_active_llm`) routes to either Tier-1 (`z170n:8080`) for fast tasks or Tier-2 (`agx-orin:8080`) for deep reasoning.
3. **RAG context** is retrieved from `orin-nano:8002` to augment prompts with relevant documents.
4. **Response** is delivered as text or synthesized to speech via `orin-nano:8880`.

### Configuration & Environment

All service endpoints are defined in `config.py` as environment variables with sensible defaults:

| Variable | Default Target | Purpose |
|:---|:---|:---|
| `LLM_HOST` / `LLM_PORT` | `127.0.0.1:8080` | Primary LLM endpoint |
| `Z170N_LLM_URL` | `192.168.1.103:8080/v1` | Tier-1 fast inference |
| `ORIN_LLM_URL` | `192.168.1.128:8080/v1` | Tier-2 deep reasoning |
| `VISION_URL` | `192.168.1.128:8082/v1/chat/completions` | On-demand vision |
| `STT_URL` | `192.168.1.116:8001/v1/audio/transcriptions` | Speech-to-text |
| `TTS_URL` | `192.168.1.116:8880/v1/audio/speech` | Text-to-speech |
| `RAG_URL` | `192.168.1.116:8002` | Semantic search |
| `MAPPER_URL` | `192.168.1.116:8003` | Spatial topology |
| `PXE_HOST` / `PXE_HTTP_PORT` | `127.0.0.1:8081` | PXE boot server |

### Deployment Model

All worker node deployments are performed exclusively through **Ansible playbooks** in `~/homelab-iac`, verified with `--check --diff` before apply (per directive DIR-007). IP addresses and ports are referenced as inventory variables, never hardcoded literals (DIR-006). The VLAN toggle on the core switch remains OFF so all cluster nodes communicate freely at Layer 2 (DIR-004).

### Active Projects

| Project | Status | Notes |
|:---|:---|:---|
| **Homelab AI Cluster** (PRJ-001) | In Progress | Tiered inference topology across `ai-master`, `z170n`, and `agx-orin` |
| **SeaweedFS NAS** (PRJ-002) | Planned | Master/Filer/Volume/S3 on 10G SFP+ node; diskless workers as volume nodes |

### Storage Directives

- **Stateful databases** (PostgreSQL/Immich, SQLite metadata) stay on local USB SSDs attached to `family-pi` (DIR-001).
- **Bulk media and objects** (photos, videos, drive files, cluster artifacts) are stored on the SeaweedFS S3/Filer endpoint (DIR-002).
- **Worker Pis boot via PXE** from `pihole-pi` with no SD cards required (DIR-003).

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 09:20 UTC.*
