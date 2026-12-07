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

The brain that routes everything. A custom Python + FastAPI application (`~/lab-runner/web.py`) listens on port **8090** and handles incoming prompts from the web UI. It never loads model weights itself. Instead, it selects the appropriate inference tier, forwards requests, and manages tool registries and state. It also serves as the Ansible controller node and Git workspace (`/home/maynard/homelab-iac`).

### Tier-0: Sensory & Memory Hub (`orin-nano`)

This node handles all non-text I/O:

| Service | Port | Engine | Purpose |
|:---|:---|:---|:---|
| **STT** | `:8001` | `faster-whisper` (`small.en`) | Transcribes voice audio with a homelab vocabulary prompt |
| **TTS** | `:8880` | `Kokoro-82M` + Great Sage crystalline stereo DSP | Speech synthesis with a fitted voice profile |
| **RAG Embedding** | `:8002` | `FastEmbed` (`BAAI/bge-small-en-v1.5`) | Generates vector embeddings for semantic search |
| **Qdrant Vector DB** | `:6333` | Qdrant on NVMe | Stores and queries embeddings for retrieval-augmented generation |
| **Mapper** | `:8003` | — | Topology/mapping service |

### Tier-1: Fast Tactician (`z170n`)

Runs `Qwen2.5-Coder-14B-Instruct` via `llama-server` on port **8080** with a 24,576-token context window and `q8_0` KV cache quantization. The GTX 1080 Ti's ~484 GB/s bandwidth delivers high token rates for rapid coding, tool-calling loops, log compression, and scouting code slices. This is the default inference path for everyday queries.

### Tier-2: Deep Strategist (`agx-orin`)

Runs `Qwen2.5-32B-Instruct` via `llama-server` on port **8080** with Flash Attention enabled and `--parallel 1`. This handles complex architecture decisions, root-cause diagnostics, and multi-file code surgery. An on-demand `Qwen2.5-VL-7B` vision model is available on port **8082** via a systemd socket activation pattern (starts only when requested).

### Edge & Gateway (`pihole`)

The Raspberry Pi handles DNS resolution (Pi-hole), DHCP, TFTP/PXE boot serving for diskless workers, Caddy as a reverse proxy, and Tailscale Serve for HTTPS gateway access from mobile devices (trusted PWA with microphone access).

---

## How It Is Deployed and Wired Together

### Configuration & Environment

All service endpoints are defined in `config.py` using environment variables with sensible defaults. Key wiring:

| Variable | Default Target | Purpose |
|:---|:---|:---|
| `LLM_HOST` / `LLM_PORT` | `127.0.0.1:8080` | Local LLM endpoint (on inference nodes) |
| `Z170N_LLM_URL` | `http://192.168.1.103:8080/v1` | Tier-1 fast inference |
| `ORIN_LLM_URL` | `http://192.168.1.128:8080/v1` | Tier-2 deep reasoning |
| `VISION_URL` | `http://192.168.1.128:8082/v1/chat/completions` | Vision model |
| `STT_URL` | `http://192.168.1.116:8001/v1/audio/transcriptions` | Speech-to-text |
| `TTS_URL` | `http://192.168.1.116:8880/v1/audio/speech` | Text-to-speech |
| `RAG_URL` | `http://192.168.1.116:8002` | Embedding/RAG service |
| `ROUTER_URL` | `http://192.168.1.116:8085/v1` | Router endpoint |
| `MAPPER_URL` | `http://192.168.1.116:8003` | Topology mapper |

### Request Flow (End-to-End)

1. **Input arrives** at `ai-master:8090` via the web UI (`raphael.home`) as text, images, or voice audio.
2. **Voice is transcribed** asynchronously by forwarding audio to `orin-nano:8001` (`faster-whisper`).
3. **Tier selection** (`_get_active_llm`) routes the prompt:
   - **Tier-1** (`z170n:8080`) for fast tool-calling loops and everyday queries.
   - **Tier-2** (`agx-orin:8080`) for complex planning and multi-file code surgery.
4. **RAG context** is retrieved from `orin-nano:8002` (FastEmbed + Qdrant) to augment prompts with relevant knowledge.
5. **Responses** may be synthesized to speech via `orin-nano:8880` (Kokoro-82M TTS).

### Deployment Methodology

All worker node deployments are performed exclusively through **Ansible playbooks** in `~/homelab-iac`, verified with `--check --diff` before apply (per directive DIR-007). IP addresses and ports are referenced as inventory variables, never hardcoded literals (DIR-006). Worker Pis boot via PXE from `pihole-pi` with no SD cards required (DIR-003). The VLAN toggle on the core switch remains OFF so all cluster nodes communicate freely at Layer 2 (DIR-004).

### Storage Architecture

Stateful databases (PostgreSQL/Immich, SQLite metadata) stay on local USB SSDs attached to `family-pi` (DIR-001). Bulk media and objects are stored on the SeaweedFS S3/Filer endpoint (DIR-002), with diskless workers serving as volume nodes in the planned SeaweedFS NAS project.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 06:16 AM EST.*
