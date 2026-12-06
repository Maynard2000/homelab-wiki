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
| **Edge Workers** | `family-pi`, `pi4-worker-01`, `sandbox-pi` | Raspberry Pi 5 (8 GB) + USB SSD, Pi 4, Pi sandbox | Docker containers, PXE-booted diskless workers, Ansible staging target |

---

## What Each Service Does (Plain English)

### Control Plane — `ai-master`

The brain that routes requests. A custom Python/FastAPI application (`~/lab-runner/web.py`) listens on port **8090** and decides which inference tier handles each prompt. It also hosts the tool registry, the Spatial Topology SVG map, and serves as the Ansible execution point for all infrastructure changes. It never loads model weights itself.

### Tier-0 — Sensory & Memory Hub (`orin-nano`)

Handles everything that isn't raw LLM inference:

- **Speech-to-Text (`:8001`):** Runs `faster-whisper` with the `small.en` model and a custom homelab vocabulary prompt so technical terms are transcribed accurately.
- **Text-to-Speech (`:8880`):** Runs `Kokoro-82M` with a fitted "Great Sage crystalline stereo DSP" for distinctive voice output.
- **RAG / Embeddings (`:8002` / `:6333`):** `FastEmbed` using `BAAI/bge-small-en-v1.5` generates embeddings; `Qdrant` vector DB on NVMe stores and retrieves them for semantic search.
- **Mapper (`:8003`):** Internal mapping service for topology and routing metadata.

### Tier-1 — Fast Tactician (`z170n`)

A dedicated discrete-GPU inference node running `Qwen2.5-Coder-14B-Instruct` via `llama-server` on port **8080** with a 24,576-token context window and q8_0 KV cache quantization. This tier handles rapid coding tasks, tool-calling loops, log compression, and scouting code slices—anything that needs speed over depth. The GTX 1080 Ti's ~484 GB/s memory bandwidth delivers high token throughput.

### Tier-2 — Deep Strategist (`agx-orin`)

The heavy-reasoning node running `Qwen2.5-32B-Instruct` via `llama-server` on port **8080** with Flash Attention and `--parallel 1`. This tier is reserved for complex architecture decisions, root-cause diagnostics, and multi-file code surgery. An on-demand vision model (`Qwen2.5-VL-7B`) is available on port **8082** via a systemd socket for image analysis tasks.

### Edge & Gateway (`pihole` + Workers)

- **Pi-hole:** DNS filtering, DHCP, and TFTP/PXE boot server for diskless worker nodes.
- **Caddy:** Reverse proxy routing external traffic.
- **cloudflared:** HTTP/2 tunnel for secure remote access.
- **Tailscale Serve:** HTTPS gateway enabling trusted mobile PWA access with microphone permissions.

---

## How It's Wired Together

### Request Flow

1. **Input arrives** via the web UI (`raphael.home`) as text, images, or voice audio.
2. **Voice is transcribed** asynchronously by forwarding audio to `orin-nano:8001` (faster-whisper).
3. **Tier selection** (`_get_active_llm` in the control plane) routes the request:
   - **Tier-1 (`z170n:8080`)** — default path for fast tool-calling loops and coding tasks.
   - **Tier-2 (`agx-orin:8080`)** — escalates complex planning and deep reasoning.
4. **RAG context** is retrieved from `orin-nano:8002` to augment prompts with relevant knowledge.
5. **Response is delivered** back through the control plane, optionally synthesized to speech via `orin-nano:8880`.

### Configuration & Environment

All service endpoints are defined in `config.py` as environment variables with sensible defaults:

| Variable | Default Target | Purpose |
|:---|:---|:---|
| `LLM_HOST` / `LLM_PORT` | `127.0.0.1:8080` | Local LLM endpoint |
| `ORIN_HOST` | `192.168.1.128` | AGX Orin (Tier-2) |
| `ORIN_NANO_HOST` | `192.168.1.116` | Orin Nano (Tier-0) |
| `Z170N_LLM_URL` | `http://192.168.1.103:8080/v1` | Tier-1 inference |
| `STT_URL` | `orin-nano:8001` | Speech-to-text |
| `TTS_URL` | `orin-nano:8880` | Text-to-speech |
| `RAG_URL` | `orin-nano:8002` | Semantic search |
| `VISION_URL` | `agx-orin:8082` | Image analysis |
| `PXE_HOST` | `127.0.0.1:8081` | PXE boot server |

### Deployment & IaC

All worker node deployments are performed exclusively through **Ansible playbooks** in the `~/homelab-iac` Git repository. Changes are verified with `--check --diff` before apply. IP addresses and ports are referenced as inventory variables, never hardcoded literals. Worker Pis boot via PXE from `pihole-pi` with no SD cards required. Stateful databases stay on local USB SSDs attached to `family-pi`, while bulk media is stored on a SeaweedFS S3/Filer endpoint. The VLAN toggle on the core switch remains OFF so all cluster nodes communicate freely at Layer 2.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 08:24 UTC.*
