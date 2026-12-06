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

The brain that routes everything. A custom Python/FastAPI application (`~/lab-runner/web.py`) listens on port **8090** and handles incoming prompts from the web UI at `raphael.home`. It never loads model weights itself. Instead, it selects the appropriate inference tier, forwards requests, and manages tool registries and state. It also serves as the Ansible controller and Git workspace (`/home/maynard/homelab-iac`).

### Tier-0: Sensory & Memory Hub — `orin-nano`

The sensory nervous system. Four services run here:

- **STT (`:8001`)** — `faster-whisper` running the `small.en` model with a custom homelab vocabulary prompt. Converts voice audio to text.
- **TTS (`:8880`)** — `Kokoro-82M` with a fitted Great Sage crystalline stereo DSP pipeline. Converts text responses to speech.
- **RAG (`:8002` / `:6333`)** — `FastEmbed` using `BAAI/bge-small-en-v1.5` for embeddings, backed by a **Qdrant** vector database on NVMe. Provides semantic search over homelab knowledge.
- **Mapper (`:8003`)** — Spatial topology mapping service.

### Tier-1: Fast Tactician — `z170n`

The sprinter. Runs `Qwen2.5-Coder-14B-Instruct` via `llama-server` on port **8080** with a 24,576-token context window and `q8_0` KV cache quantization. The GTX 1080 Ti's 11 GB VRAM at ~484 GB/s bandwidth delivers high token rates for rapid coding, tool-calling loops, log compression, and scouting code slices. This is the default inference path for everyday queries.

### Tier-2: Deep Strategist — `agx-orin`

The marathon thinker. Runs `Qwen2.5-32B-Instruct` via `llama-server` on port **8080** with Flash Attention and `--parallel 1`. Used for complex architecture decisions, root-cause diagnostics, and multi-file code surgery. Also hosts an on-demand vision model (`Qwen2.5-VL-7B`) on port **8082** via a systemd socket activation pattern.

### Edge & Gateway — `pihole` and Workers

The network perimeter. `pihole` runs Pi-hole for DNS/DHCP with TFTP/PXE boot support, Caddy as a reverse proxy, and `cloudflared` for tunneling. Worker Pis (`family-pi`, `pi4-worker-01`, `sandbox-pi`) boot via PXE from `pihole` with no SD cards required. `family-pi` hosts stateful databases (PostgreSQL/Immich, SQLite metadata) on local USB SSDs and runs consolidated Docker containers.

---

## How It's Wired Together

### Request Flow

1. **Input arrives** at `ai-master:8090` via the web UI (`raphael.home`) as text, images, or voice.
2. **Voice is transcribed** asynchronously by forwarding audio to `orin-nano:8001` (`faster-whisper`).
3. **Tier selection** (`_get_active_llm`) routes to the appropriate model:
   - **Tier-1 (`z170n:8080`)** — default for fast tool-calling loops and everyday queries.
   - **Tier-2 (`agx-orin:8080`)** — escalates for complex planning and code surgery.
4. **RAG lookups** hit `orin-nano:8002` for semantic search before or during inference.
5. **Responses** can be synthesized to speech via `orin-nano:8880` (TTS).

### Configuration & Environment

All service endpoints are defined as environment variables in `config.py`, loaded from a `.env` file. Key variables include:

| Variable | Default | Purpose |
|:---|:---|:---|
| `LLM_HOST` / `LLM_PORT` | `127.0.0.1:8080` | Local LLM endpoint |
| `Z170N_LLM_URL` | `http://192.168.1.103:8080/v1` | Tier-1 fast tactician |
| `ORIN_LLM_URL` | `http://192.168.1.128:8080/v1` | Tier-2 deep strategist |
| `VISION_URL` | `http://192.168.1.128:8082/v1/chat/completions` | On-demand vision model |
| `STT_URL` | `http://192.168.1.116:8001/v1/audio/transcriptions` | Speech-to-text |
| `TTS_URL` | `http://192.168.1.116:8880/v1/audio/speech` | Text-to-speech |
| `RAG_URL` | `http://192.168.1.116:8002` | Semantic search |
| `MAPPER_URL` | `http://192.168.1.116:8003` | Spatial topology mapper |

### Deployment & Governance

- **Ansible playbooks** in `~/homelab-iac` provision all worker services declaratively. Deployments are verified with `--check --diff` before apply (DIR-007).
- **IP addresses and ports** are referenced as inventory variables, never hardcoded (DIR-006).
- **Worker Pis boot via PXE** from `pihole` with no SD cards (DIR-003).
- **Stateful databases** stay on local USB SSDs on `family-pi` (DIR-001); bulk media goes to SeaweedFS S3/Filer (DIR-002).
- **VLAN toggle** on the Goalake core switch remains OFF so all cluster nodes communicate freely at Layer 2 (DIR-004).

### Active Projects

| ID | Project | Status | Notes |
|:---|:---|:---|:---|
| PRJ-001 | Homelab AI Cluster | In Progress | Tiered inference topology across `ai-master`, `z170n`, and `agx-orin` |
| PRJ-002 | SeaweedFS NAS | Planned | Master/Filer/Volume/S3 on 10G SFP+ node; diskless workers as volume nodes |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 22:10 UTC.*
