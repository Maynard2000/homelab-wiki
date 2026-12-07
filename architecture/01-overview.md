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
| **Family Pi** | `family-pi` | `192.168.1.x` | Raspberry Pi 5 (8 GB) + USB SSD | Consolidated Docker services, stateful databases (PostgreSQL/Immich) |

---

## What Each Service Does in Plain English

### Control Plane (`ai-master`)

The brain that never touches a GPU. A custom Python/FastAPI application (`~/lab-runner/web.py`) listens on port **8090** and handles all request routing, tool registry lookups, and state management. It also serves as the Ansible controller node and Git workspace (`/home/maynard/homelab-iac`). Configuration is driven by environment variables loaded from a `.env` file via `config.py`, which resolves every downstream service URL—LLM endpoints, STT, TTS, RAG, vision, PXE, and mapper—so no IP or port is ever hardcoded in playbooks (per directive **DIR-006**).

### Tier-0: Sensory & Memory Hub (`orin-nano`)

This Jetson Orin Nano handles everything that isn't text generation:

| Service | Port | Engine | Purpose |
|:---|:---|:---|:---|
| **STT** | `:8001` | `faster-whisper` (`small.en`) | Transcribes voice audio with a homelab vocabulary prompt for domain-specific terms |
| **TTS** | `:8880` | `Kokoro-82M` + Great Sage DSP | Synthesizes speech with a fitted crystalline stereo DSP profile |
| **RAG Embedding** | `:8002` | `FastEmbed` (`BAAI/bge-small-en-v1.5`) | Generates vector embeddings for semantic search |
| **Qdrant Vector DB** | `:6333` | Qdrant on NVMe | Stores and queries embeddings for retrieval-augmented generation |
| **Mapper** | `:8003` | — | Spatial topology mapping service |

### Tier-1: Fast Tactician (`z170n`)

A dedicated discrete-GPU inference node running `Qwen2.5-Coder-14B-Instruct` via `llama-server` on port **8080** with a 24,576-token context window and `q8_0` KV cache quantization. The GTX 1080 Ti's ~484 GB/s memory bandwidth makes this the default path for rapid coding, tool-calling loops, log compression, and scouting code slices. Wi-Fi is disabled; the node connects via wired 2.5GbE.

### Tier-2: Deep Strategist (`agx-orin`)

The AGX Orin's 32 GB unified RAM accommodates `Qwen2.5-32B-Instruct` on port **8080** with Flash Attention enabled and `--parallel 1`. This is the escalation target for complex architecture decisions, root-cause diagnostics, and multi-file code surgery. An on-demand vision model (`Qwen2.5-VL-7B`) runs on port **8082** via a systemd socket, spinning up only when image analysis is requested.

### Edge & Gateway (`pihole` + Workers)

The Raspberry Pi handles DNS resolution (Pi-hole with `pihole-FTL`), DHCP, TFTP/PXE boot serving, and a Caddy reverse proxy. Tailscale Serve provides HTTPS gateway access for trusted mobile PWA and microphone access. Worker Pis boot via PXE from `pihole-pi` with no SD cards required (directive **DIR-003**).

---

## How It Is Deployed & Wired Together

### Request Flow

1. **Input arrives** at `ai-master:8090` via the web UI (`raphael.home`) as text, images, or voice audio.
2. **Voice is forwarded** asynchronously to `orin-nano:8001` for transcription.
3. **Tier selection** (`_get_active_llm` in the harness) routes to Tier-1 (`z170n:8080`) by default for fast tool-calling, or escalates to Tier-2 (`agx-orin:8080`) for complex reasoning.
4. **RAG context** is retrieved from `orin-nano:8002` (embedding) and `:6333` (Qdrant) before prompt assembly.
5. **Responses** may be synthesized to speech via `orin-nano:8880` (TTS).

### Configuration & Service URLs

All endpoints are resolved through `config.py`, which reads from environment variables with sensible defaults:

| Config Variable | Default Target |
|:---|:---|
| `LLM_HOST` / `LLM_PORT` | `127.0.0.1:8080` (local fallback) |
| `Z170N_LLM_URL` | `http://192.168.1.103:8080/v1` |
| `ORIN_LLM_URL` | `http://192.168.1.128:8080/v1` |
| `VISION_URL` | `http://192.168.1.128:8082/v1/chat/completions` |
| `STT_URL` | `http://192.168.1.116:8001/v1/audio/transcriptions` |
| `TTS_URL` | `http://192.168.1.116:8880/v1/audio/speech` |
| `RAG_URL` | `http://192.168.1.116:8002` |
| `MAPPER_URL` | `http://192.168.1.116:8003` |
| `ROUTER_URL` | `http://192.168.1.116:8085/v1` |

### Deployment Pipeline

All worker node deployments are performed exclusively through Ansible playbooks in `~/homelab-iac`, verified with `--check --diff` before apply (directive **DIR-007**). The `ai-master` serves as the Ansible controller. The `sandbox-pi` (`192.168.1.99`) acts as a staging and smoke-test target before changes hit production nodes.

### Storage & Networking Directives

- **Stateful databases** (PostgreSQL/Immich, SQLite metadata) stay on local USB SSDs attached to `family-pi` (**DIR-001**).
- **Bulk media and objects** are stored on the SeaweedFS S3/Filer endpoint (**DIR-002**), with a planned 10G SFP+ node for Master/Filer/Volume/S3 roles.
- **VLAN toggle** on the Goalake core switch must remain OFF so all cluster nodes communicate freely at Layer 2 (**DIR-004**).

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 09:33 PM EST.*
