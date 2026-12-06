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
| **Edge Workers** | `family-pi`, `pi4-worker-01`, `sandbox-pi` | Raspberry Pi 4/5 | Lightweight workers, Docker containers, PXE-booted diskless nodes |

---

## What Each Service Does in Plain English

### Control Plane — `ai-master` (`192.168.1.102`)

The brain that routes everything. A custom Python/FastAPI application (`~/lab-runner/web.py`) listens on port **8090** and serves as the single entry point for all user requests. It never loads model weights itself. Instead, it selects the appropriate inference tier, forwards requests, and manages tool registries and state. It also acts as the Ansible controller and Git workspace (`/home/maynard/homelab-iac`), making it the deployment authority for the entire cluster.

### Tier-0: Sensory & Memory Hub — `orin-nano` (`192.168.1.116`)

Handles all non-LLM I/O:

| Service | Port | What It Does |
|:---|:---|:---|
| **STT** (`faster-whisper`, `small.en`) | `:8001` | Transcribes voice audio to text using a homelab-specific vocabulary prompt for accurate jargon recognition. |
| **TTS** (`Kokoro-82M` + DSP) | `:8880` | Synthesizes speech with a fitted "Great Sage crystalline stereo" DSP profile for distinctive voice output. |
| **RAG** (`FastEmbed` + `Qdrant`) | `:8002` / `:6333` | Embeds documents using `BAAI/bge-small-en-v1.5` and stores vectors in Qdrant on NVMe for semantic retrieval-augmented generation. |
| **Mapper** | `:8003` | Spatial topology mapping service. |

### Tier-1: Fast Tactician — `z170n` (`192.168.1.103`)

Runs `Qwen2.5-Coder-14B-Instruct` via `llama-server` on port **8080** with a 24,576-token context window and `q8_0` KV cache quantization. This is the default inference path for rapid coding, tool-calling loops, log compression, and scouting code slices. The GTX 1080 Ti's ~484 GB/s memory bandwidth delivers high token throughput. Wi-Fi is disabled; the node uses wired 2.5GbE.

### Tier-2: Deep Strategist — `agx-orin` (`192.168.1.128`)

Runs `Qwen2.5-32B-Instruct` via `llama-server` on port **8080** with Flash Attention enabled and `--parallel 1` for complex architecture planning, root-cause diagnostics, and multi-file code surgery. An on-demand vision model (`Qwen2.5-VL-7B`) is available on port **8082** via a systemd socket activation pattern—spinning up only when image analysis is requested.

### Edge & Gateway — `pihole`

Provides DNS resolution and DHCP via Pi-hole (`pihole-FTL`), TFTP/PXE boot services for diskless worker provisioning, a Caddy reverse proxy, and a `cloudflared` tunnel (`http2`) for secure external access. Tailscale Serve provides the HTTPS gateway for trusted mobile PWA and microphone access.

---

## How It Is Deployed & Wired Together

### Request Flow

1. **Input arrives** at `ai-master:8090` via the web UI (`raphael.home`) as text, images, or voice.
2. **Voice is transcribed** asynchronously by forwarding audio to `orin-nano:8001`.
3. **Tier selection** (`_get_active_llm`) routes to `z170n:8080` (Tier-1) by default for fast tasks, or escalates to `agx-orin:8080` (Tier-2) for complex reasoning.
4. **RAG retrieval** queries `orin-nano:8002` for relevant context before inference.
5. **Response** is delivered back through the control plane; optional TTS synthesis routes to `orin-nano:8880`.

### Configuration & Environment

All service endpoints are defined as environment variables in `config.py` (loaded from `.env`), never hardcoded—enforced by directive **DIR-006**. Key variables include `Z170N_LLM_URL`, `ORIN_LLM_URL`, `STT_URL`, `TTS_URL`, `RAG_URL`, and `VISION_URL`.

### Deployment Method

All worker node deployments are performed exclusively through Ansible playbooks in `~/homelab-iac`, verified with `--check --diff` before apply (directive **DIR-007**). Worker Pis boot via PXE from `pihole-pi` with no SD cards required (directive **DIR-003**). The VLAN toggle on the core switch remains OFF so all nodes communicate freely at Layer 2 (directive **DIR-004**).

### Storage Architecture

Stateful databases (PostgreSQL/Immich, SQLite metadata) stay on local USB SSDs attached to `family-pi` (directive **DIR-001**). Bulk media and objects are stored on the SeaweedFS S3/Filer endpoint (directive **DIR-002**), with a planned 10G SFP+ node serving as Master/Filer/Volume and diskless workers as volume nodes.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 18:16 UTC.*
