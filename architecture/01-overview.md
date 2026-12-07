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

The brain that routes everything. A custom Python/FastAPI application (`~/lab-runner/web.py`) listens on port `8090` and handles incoming prompts from the web UI at `raphael.home`. It never loads model weights itself. Instead, it selects the appropriate inference tier, forwards requests, and manages tool registries and session state. It also serves as the Ansible controller node and Git workspace (`/home/maynard/homelab-iac`).

### Tier-0: Sensory & Memory Hub (`orin-nano`)

This node handles all non-LLM I/O:

- **STT (`:8001`)** — `faster-whisper` running the `small.en` model with a custom homelab vocabulary prompt. Converts voice audio to text.
- **TTS (`:8880`)** — `Kokoro-82M` with a fitted "Great Sage" crystalline stereo DSP pipeline. Converts text responses back to speech.
- **RAG (`:8002` / `:6333`)** — `FastEmbed` using `BAAI/bge-small-en-v1.5` for embeddings, backed by a `Qdrant` vector database on NVMe. Provides semantic search over homelab knowledge.
- **Mapper (`:8003`)** — Spatial topology mapping service.

### Tier-1: Fast Tactician (`z170n`)

A dedicated discrete-GPU inference node. Runs `Qwen2.5-Coder-14B-Instruct` via `llama-server` on port `8080` with 24,576 context length and `q8_0` KV cache quantization. The GTX 1080 Ti's ~484 GB/s bandwidth delivers high token rates for rapid coding, tool-calling loops, log compression, and scouting code slices. This is the default path for everyday queries.

### Tier-2: Deep Strategist (`agx-orin`)

Handles complex architecture decisions, root-cause diagnostics, and multi-file code surgery. Runs `Qwen2.5-32B-Instruct` via `llama-server` on port `8080` with Flash Attention enabled and `--parallel 1`. Also hosts an on-demand vision model (`Qwen2.5-VL-7B` on `:8082`) via a systemd socket activation pattern—spinning up only when image analysis is needed.

### Edge & Gateway (`pihole`)

A Raspberry Pi running Pi-hole for DNS/DHCP with TFTP/PXE boot support (worker Pis boot via PXE with no SD cards), Caddy as a reverse proxy, and Tailscale Serve providing HTTPS gateway access for trusted mobile PWA and microphone access.

---

## How It Is Deployed & Wired Together

### Request Flow

1. **Input arrives** at `ai-master:8090` via the web UI (`raphael.home`) as text, images, or voice.
2. **Voice** is forwarded asynchronously to `orin-nano:8001` for transcription.
3. **Tier selection** (`_get_active_llm` in the harness) routes to Tier-1 (`z170n:8080`) for fast queries or escalates to Tier-2 (`agx-orin:8080`) for complex reasoning.
4. **RAG context** is retrieved from `orin-nano:8002` before inference.
5. **Response** is returned; if voice output is requested, text is sent to `orin-nano:8880` for TTS.

### Configuration & Environment

All service URLs are managed via environment variables in `config.py` (loaded from `.env`), never hardcoded. Key variables include `Z170N_LLM_URL`, `ORIN_LLM_URL`, `VISION_URL`, `STT_URL`, `TTS_URL`, `RAG_URL`, and `MAPPER_URL`. IP addresses and ports are referenced as inventory variables per operator directive (DIR-006).

### Infrastructure as Code

All worker deployments are performed exclusively through Ansible playbooks in `~/homelab-iac`, verified with `--check --diff` before apply (DIR-007). The `sandbox-pi` (`192.168.1.99`) serves as the staging and smoke-test target before changes hit production nodes.

### Storage Architecture

Per operator directives: stateful databases (PostgreSQL/Immich, SQLite metadata) stay on local USB SSDs attached to `family-pi` (DIR-001). Bulk media and objects are stored on a SeaweedFS S3/Filer endpoint (DIR-002). Worker Pis boot via PXE from `pihole-pi` with no SD cards (DIR-003).

### Network Constraints

The VLAN toggle on the Goalake core switch must remain OFF so all cluster nodes communicate freely at Layer 2 (DIR-004). The `z170n` has Wi-Fi disabled and uses wired 2.5GbE connectivity.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 02:02 AM EST.*
