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

The brain that routes requests. A custom Python/FastAPI application (`~/lab-runner/web.py`) listens on port **8090** and handles all incoming prompts. It never loads model weights itself. Instead, it selects the right inference tier, forwards requests, and manages tool registries and state. It also serves as the Ansible controller node and Git workspace (`/home/maynard/homelab-iac`).

### Tier-0: Sensory & Memory Hub — `orin-nano`

The ears, mouth, and long-term memory of the system:

| Service | Port | What It Does |
|:---|:---|:---|
| **STT** (`faster-whisper`, `small.en`) | `:8001` | Transcribes voice audio to text using a homelab vocabulary prompt for domain accuracy |
| **TTS** (`Kokoro-82M` + DSP) | `:8880` | Synthesizes speech with a fitted "Great Sage crystalline stereo" DSP profile |
| **RAG** (`FastEmbed` + `Qdrant`) | `:8002` / `:6333` | Embeds documents using `BAAI/bge-small-en-v1.5` and stores vectors in Qdrant on NVMe for semantic search |
| **Mapper** | `:8003` | Spatial topology mapping service |

### Tier-1: Fast Tactician — `z170n`

The speed demon. Runs `Qwen2.5-Coder-14B-Instruct` via `llama-server` on a GTX 1080 Ti with 11 GB VRAM and ~484 GB/s bandwidth. Configured with 24,576 context length and q8_0 KV cache quantization. Handles rapid coding tasks, tool-calling loops, log compression, and scouting code slices. This is the default inference path for everyday queries.

### Tier-2: Deep Strategist — `agx-orin`

The heavyweight reasoner. Runs `Qwen2.5-32B-Instruct` via `llama-server` with Flash Attention and `--parallel 1` on 32 GB unified RAM. Used for complex architecture decisions, root-cause diagnostics, and multi-file code surgery. Also hosts an on-demand `Qwen2.5-VL-7B` vision model on port **8082** via systemd socket activation.

### Edge & Gateway — `pihole` + Workers

The network plumbing. Pi-hole provides DNS, DHCP, TFTP, and PXE boot services (workers boot without SD cards). Caddy acts as a reverse proxy. `cloudflared` establishes a tunnel for HTTPS access. Edge workers run lightweight Docker containers and serve as PXE-booted diskless nodes.

---

## How It Is Deployed & Wired Together

### Deployment Method

All worker services are provisioned via **Ansible playbooks** in `~/homelab-iac`. Deployments are verified with `--check --diff` before apply (directive DIR-007). IP addresses and ports are referenced as inventory variables, never hardcoded (DIR-006). The `sandbox-pi` (`192.168.1.99`) serves as the Ansible staging and smoke-test target.

### Request Flow (End-to-End)

1. **Input arrives** via the web UI (`raphael.home`) as text, images, or voice audio.
2. **Voice audio** is forwarded asynchronously to `orin-nano:8001` for transcription.
3. **Tier selection** (`_get_active_llm` in the control plane) routes to:
   - **Tier-1** (`z170n:8080`) for fast tool-calling loops and everyday queries.
   - **Tier-2** (`agx-orin:8080`) for complex planning and code surgery.
4. **RAG context** is retrieved from `orin-nano:8002` to augment prompts with semantic search results.
5. **Responses** are synthesized to speech via `orin-nano:8880` when voice output is requested.

### Key Configuration (from `config.py`)

| Variable | Default Target | Purpose |
|:---|:---|:---|
| `LLM_HOST` / `LLM_PORT` | `127.0.0.1:8080` | Local LLM endpoint |
| `ORIN_HOST` | `192.168.1.128` | AGX Orin (Tier-2) |
| `ORIN_NANO_HOST` | `192.168.1.116` | Orin Nano (Tier-0) |
| `Z170N_LLM_URL` | `http://192.168.1.103:8080/v1` | Tier-1 fast inference |
| `ROUTER_URL` | `http://192.168.1.116:8085/v1` | Router service on Orin Nano |
| `STT_URL` | `http://192.168.1.116:8001/v1/audio/transcriptions` | Speech-to-text |
| `TTS_URL` | `http://192.168.1.116:8880/v1/audio/speech` | Text-to-speech |
| `RAG_URL` | `http://192.168.1.116:8002` | Semantic search |
| `VISION_URL` | `http://192.168.1.128:8082/v1/chat/completions` | Vision model |
| `MAPPER_URL` | `http://192.168.1.116:8003` | Spatial mapper |

### Storage & Networking Directives

- **Stateful databases** (PostgreSQL/Immich, SQLite metadata) stay on local USB SSDs attached to `family-pi` (DIR-001).
- **Bulk media** (photos, videos, drive files, cluster artifacts) are stored on the **SeaweedFS** S3/Filer endpoint (DIR-002).
- **Worker Pis boot via PXE** from `pihole-pi` with no SD cards required (DIR-003).
- **VLAN toggle** on the Goalake core switch remains OFF so all cluster nodes communicate freely at Layer 2 (DIR-004).

### Active Projects

| ID | Name | Status | Notes |
|:---|:---|:---|:---|
| PRJ-001 | Homelab AI Cluster | In Progress | Tiered inference topology across `ai-master`, `z170n`, and `agx-orin` |
| PRJ-002 | SeaweedFS NAS | Planned | Master/Filer/Volume/S3 on a 10G SFP+ node; diskless workers as volume nodes |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 09:53 UTC.*
