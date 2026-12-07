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
| **Edge & Gateway** | `pihole` | `192.168.1.x` | Raspberry Pi 4/5 | Pi-hole DNS/DHCP/TFTP/PXE, Caddy reverse proxy, `cloudflared` tunnel |
| **Edge Workers** | `family-pi`, `pi4-worker-01`, `sandbox-pi` | `192.168.1.99` (sandbox) | Raspberry Pi 4/5 | Lightweight edge workers, Ansible staging & smoke-test target |

---

## What Each Service Does in Plain English

### Control Plane — `ai-master`

The brain that never touches a GPU. A custom Python + FastAPI/Uvicorn application (`~/lab-runner/web.py`) listens on port **8090** and handles all incoming requests. It routes prompts to the appropriate inference tier, manages a tool registry for function-calling loops, and serves as the Ansible execution host for the entire homelab. The Git workspace at `/home/maynard/homelab-iac` holds all declarative infrastructure code.

### Tier-0: Sensory & Memory Hub — `orin-nano`

This Jetson Orin Nano handles everything that isn't raw LLM inference:

| Service | Port | What It Does |
|:---|:---|:---|
| **STT** (`faster-whisper`, `small.en`) | `:8001` | Transcribes voice audio to text using a homelab-specific vocabulary prompt for accurate recognition of technical terms. |
| **TTS** (`Kokoro-82M` + DSP) | `:8880` | Synthesizes speech with a fitted "Great Sage crystalline stereo" DSP profile for distinctive voice output. |
| **RAG** (`FastEmbed` + `Qdrant`) | `:8002` / `:6333` | Embeds documents using `BAAI/bge-small-en-v1.5` and stores vectors in Qdrant on NVMe for semantic search and retrieval-augmented generation. |
| **Mapper** | `:8003` | Provides spatial/topology mapping services for the homelab. |

### Tier-1: Fast Tactician — `z170n`

A dedicated discrete-GPU inference node running `Qwen2.5-Coder-14B-Instruct` via `llama-server` on port **8080** with a 24,576-token context window and `q8_0` KV cache quantization. The GTX 1080 Ti's ~484 GB/s memory bandwidth delivers high token rates for rapid coding, tool-calling loops, log compression, and scouting code slices. Wi-Fi is disabled; the node connects via wired 2.5GbE.

### Tier-2: Deep Strategist — `agx-orin`

The AGX Orin's 32 GB unified RAM accommodates `Qwen2.5-32B-Instruct` on port **8080** with Flash Attention enabled and `--parallel 1` for complex architecture planning, root-cause diagnostics, and multi-file code surgery. A separate vision model (`Qwen2.5-VL-7B`) runs on-demand via a systemd socket on port **8082**, spinning up only when image analysis is needed.

### Edge & Gateway — `pihole` and Workers

The Raspberry Pi gateway runs **Pi-hole** for DNS/DHCP with TFTP/PXE boot support (worker Pis boot via PXE with no SD cards), **Caddy** as a reverse proxy, and **`cloudflared`** for a `cloudflared` tunnel over HTTP/2. **Tailscale Serve** provides HTTPS gateway access for trusted mobile PWA and microphone access.

---

## How It Is Deployed and Wired Together

### Request Routing & Escalation

1. **Input Ingestion:** Prompts arrive via the web UI (`raphael.home`) as text, images, or voice audio. Voice audio is forwarded asynchronously to `orin-nano:8001` for transcription.
2. **Tier Selection (`_get_active_llm`):** The control plane selects the appropriate model tier. Tier-1 (`z170n` 14B) is the default path for fast tool-calling loops. Complex planning escalates to Tier-2 (`agx-orin` 32B).
3. **RAG Augmentation:** Semantic search queries hit `orin-nano:8002` to retrieve relevant context before inference.

### Configuration & Environment Variables

All service endpoints are defined in `config.py` as environment variables with sensible defaults—never hardcoded:

| Variable | Default | Purpose |
|:---|:---|:---|
| `LLM_HOST` / `LLM_PORT` | `127.0.0.1:8080` | Local LLM endpoint |
| `Z170N_LLM_URL` | `http://192.168.1.103:8080/v1` | Tier-1 fast tactician |
| `ORIN_LLM_URL` | `http://192.168.1.128:8080/v1` | Tier-2 deep strategist |
| `VISION_URL` | `http://192.168.1.128:8082/v1/chat/completions` | On-demand vision model |
| `STT_URL` | `http://192.168.1.116:8001/v1/audio/transcriptions` | Speech-to-text |
| `TTS_URL` | `http://192.168.1.116:8880/v1/audio/speech` | Text-to-speech |
| `RAG_URL` | `http://192.168.1.116:8002` | Semantic RAG search |
| `MAPPER_URL` | `http://192.168.1.116:8003` | Topology mapper |
| `PXE_HOST` / `PXE_HTTP_PORT` | `127.0.0.1:8081` | PXE boot server |

### Infrastructure-as-Code Workflow

All worker node deployments are performed exclusively through Ansible playbooks in `~/homelab-iac`, verified with `--check --diff` before apply. The `sandbox-pi` (`192.168.1.99`) serves as the Ansible staging and smoke-test target. IP addresses and ports are referenced as inventory variables, never hardcoded literals.

### Storage & Networking Directives

- **Stateful databases** (PostgreSQL/Immich, SQLite metadata) stay on local USB SSDs attached to `family-pi`.
- **Bulk media and objects** are stored on the SeaweedFS S3/Filer endpoint.
- **Worker Pis boot via PXE** from `pihole-pi` with no SD cards required.
- **VLAN toggle** on the Goalake core switch remains OFF so all cluster nodes communicate freely at Layer 2.

### Active Projects

| ID | Name | Status | Notes |
|:---|:---|:---|:---|
| PRJ-001 | Homelab AI Cluster | In Progress | Tiered inference topology across `ai-master`, `z170n`, and `agx-orin` |
| PRJ-002 | SeaweedFS NAS | Planned | Master/Filer/Volume/S3 on a 10G SFP+ node; diskless workers as volume nodes |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 00:07 UTC.*
