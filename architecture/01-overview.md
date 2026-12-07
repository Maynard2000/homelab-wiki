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

## What Each Service Does (Plain English)

### Control Plane — `ai-master`

The brain that never touches a GPU. A custom Python/FastAPI application (`~/lab-runner/web.py`) listens on port **8090** and handles all request routing, tool registry lookups, and state management. When a user sends a prompt via the web UI at `raphael.home`, the control plane decides which tier should handle it. It also serves as the Ansible controller node, executing playbooks from the Git workspace at `/home/maynard/homelab-iac`.

### Tier-0: Sensory & Memory Hub — `orin-nano`

This Jetson Orin Nano handles all non-LLM I/O:

| Service | Port | What It Does |
|:---|:---|:---|
| **STT** | `:8001` | Runs `faster-whisper` with the `small.en` model and a custom homelab vocabulary prompt. Transcribes voice audio to text. |
| **TTS** | `:8880` | Runs `Kokoro-82M` with a fitted "Great Sage crystalline stereo DSP" for speech synthesis. |
| **RAG** | `:8002` / `:6333` | `FastEmbed` using `BAAI/bge-small-en-v1.5` for embeddings, backed by a **Qdrant** vector database on NVMe for semantic search. |
| **Mapper** | `:8003` | Spatial topology mapping service. |

### Tier-1: Fast Tactician — `z170n`

A desktop-class machine with a GTX 1080 Ti (11 GB VRAM, ~484 GB/s bandwidth). Runs `Qwen2.5-Coder-14B-Instruct` via `llama-server` on port **8080** with a 24,576-token context window and `q8_0` KV cache quantization. This is the default path for rapid coding, tool-calling loops, log compression, and scouting code slices. Wi-Fi is disabled; the node uses wired 2.5GbE.

### Tier-2: Deep Strategist — `agx-orin`

An NVIDIA Jetson AGX Orin with 32 GB unified RAM. Runs `Qwen2.5-32B-Instruct` via `llama-server` on port **8080** with Flash Attention enabled and `--parallel 1`. This handles complex architecture decisions, root-cause diagnostics, and multi-file code surgery. An on-demand vision model (`Qwen2.5-VL-7B`) is available on port **8082** via a systemd socket activation pattern—spinning up only when image analysis is needed.

### Edge & Gateway — `pihole`

A Raspberry Pi running **Pi-hole** for DNS/DHCP with TFTP/PXE boot support (worker Pis boot via PXE with no SD cards), **Caddy** as a reverse proxy, and **Tailscale Serve** for HTTPS gateway access from mobile devices (trusted PWA with microphone access). A `cloudflared` tunnel (`http2`) is also configured.

---

## How It Is Wired Together

### Request Flow (End-to-End)

1. **Input arrives** at `ai-master:8090` via the web UI (`raphael.home`) as text, images, or voice audio.
2. **Voice → STT:** Audio is forwarded asynchronously to `orin-nano:8001` (`faster-whisper`) for transcription.
3. **Tier selection** (`_get_active_llm`): The control plane routes to the appropriate tier based on task complexity.
4. **Tier-1 default:** Fast queries hit `z170n:8080` (14B Coder model) for tool-calling loops and everyday tasks.
5. **Tier-2 escalation:** Complex planning escalates to `agx-orin:8080` (32B model).
6. **RAG retrieval:** Semantic search queries hit `orin-nano:8002` for context-augmented responses.
7. **TTS output:** Speech responses are synthesized at `orin-nano:8880`.

### Configuration & Environment Variables

All service endpoints are managed via environment variables in `config.py` (loaded from `.env`), never hardcoded:

| Variable | Default | Purpose |
|:---|:---|:---|
| `LLM_HOST` / `LLM_PORT` | `127.0.0.1:8080` | Primary LLM endpoint |
| `Z170N_LLM_URL` | `http://192.168.1.103:8080/v1` | Tier-1 fast tactician |
| `ORIN_LLM_URL` | `http://192.168.1.128:8080/v1` | Tier-2 deep strategist |
| `VISION_URL` | `http://192.168.1.128:8082/v1/chat/completions` | On-demand vision model |
| `STT_URL` | `http://192.168.1.116:8001/v1/audio/transcriptions` | Speech-to-text |
| `TTS_URL` | `http://192.168.1.116:8880/v1/audio/speech` | Text-to-speech |
| `RAG_URL` | `http://192.168.1.116:8002` | Semantic search |
| `MAPPER_URL` | `http://192.168.1.116:8003` | Spatial topology mapper |
| `ROUTER_URL` | `http://192.168.1.116:8085/v1` | Router endpoint |

### Deployment & IaC

All worker node deployments are performed exclusively through **Ansible playbooks** in `~/homelab-iac`, verified with `--check --diff` before apply. The `profile_user.yaml` enforces locked directives including: stateful databases stay on local USB SSDs on `family-pi`, bulk media uses SeaweedFS S3/Filer, worker Pis boot via PXE from `pihole-pi`, and the VLAN toggle on the core switch must remain OFF for Layer 2 communication. IP addresses and ports are referenced as inventory variables, never hardcoded literals.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 10:42 AM EST.*
