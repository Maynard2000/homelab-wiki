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
| **Edge Workers** | `family-pi`, `pi4-worker-01`, `sandbox-pi` | Raspberry Pi 4/5 | Lightweight edge workers; `sandbox-pi` serves as Ansible staging & smoke-test target (`192.168.1.99`) |

---

## What Each Service Does (Plain English)

### Control Plane — `ai-master` (`192.168.1.102`)

The brain that routes everything. A custom Python/FastAPI application (`~/lab-runner/web.py`) listens on port **8090** and handles incoming prompts from the web UI at `raphael.home`. It performs **tier selection** via a `_get_active_llm` function: routine coding and tool-calling loops go to the fast Tier-1 node (`z170n`), while complex architecture questions and multi-file code surgery escalate to the deep Tier-2 node (`agx-orin`). The control plane also hosts the Ansible controller and the Git workspace (`/home/maynard/homelab-iac`), making it the single point of infrastructure change.

### Tier-0: Sensory & Memory Hub — `orin-nano` (`192.168.1.116`)

This node handles everything that isn't LLM inference:

| Service | Port | What It Does |
|:---|:---|:---|
| **STT** (`faster-whisper`, `small.en`) | `:8001` | Transcribes voice audio using a homelab-specific vocabulary prompt so technical terms are recognized correctly. |
| **TTS** (`Kokoro-82M` + DSP) | `:8880` | Synthesizes speech with a fitted "Great Sage crystalline stereo" DSP profile for distinctive voice output. |
| **RAG** (`FastEmbed` + `Qdrant`) | `:8002` / `:6333` | Embeds documents using `BAAI/bge-small-en-v1.5` and stores/searches vectors in Qdrant on NVMe for semantic retrieval. |
| **Mapper** | `:8003` | Generates the Spatial Topology SVG map of the homelab. |

### Tier-1: Fast Tactician — `z170n` (`192.168.1.103`)

A dedicated discrete-GPU inference node running `Qwen2.5-Coder-14B-Instruct` via `llama-server` on port **8080** with a 24,576-token context window and `q8_0` KV cache quantization. The GTX 1080 Ti's ~484 GB/s memory bandwidth delivers high token rates for rapid coding, tool-calling loops, log compression, and scouting code slices. Wi-Fi is disabled; the node connects via wired 2.5GbE.

### Tier-2: Deep Strategist — `agx-orin`

The NVIDIA Jetson AGX Orin (32 GB unified RAM) runs `Qwen2.5-32B-Instruct` via `llama-server` on port **8080** with Flash Attention enabled and `--parallel 1`. This handles complex architecture planning, root-cause diagnostics, and multi-file code surgery where depth matters more than speed. An on-demand **vision model** (`Qwen2.5-VL-7B`) is available on port **8082** via a systemd socket activation pattern—spinning up only when image analysis is requested.

### Edge & Gateway — `pihole`

A Raspberry Pi serving as the network's DNS resolver (Pi-hole with `pihole-FTL`), DHCP server, and TFTP/PXE boot server. It also runs **Caddy** as a reverse proxy and a **`cloudflared`** tunnel (`http2`) for secure external access. Worker Pis boot via PXE from this node with no SD cards required (directive DIR-003).

---

## How It Is Wired Together

### Request Flow

1. **Input arrives** at `ai-master:8090` via the web UI (`raphael.home`) as text, images, or voice.
2. **Voice** is forwarded asynchronously to `orin-nano:8001` for transcription.
3. **Tier selection** (`_get_active_llm`) routes the prompt:
   - **Tier-1** (`z170n:8080`) for fast tool-calling and coding.
   - **Tier-2** (`agx-orin:8080`) for deep reasoning and architecture.
4. **RAG context** is retrieved from `orin-nano:8002` to augment prompts with relevant documents.
5. **Response** is delivered back through the control plane; optional TTS output flows through `orin-nano:8880`.

### Configuration & Environment

All host addresses and ports are managed via environment variables in `config.py` (loaded from `.env`), never hardcoded (directive DIR-006). Key variables include `Z170N_LLM_URL`, `ORIN_LLM_URL`, `STT_URL`, `TTS_URL`, `RAG_URL`, and `VISION_URL`.

### Deployment & Governance

- **Ansible playbooks** in `~/homelab-iac` provision all worker services declaratively, verified with `--check --diff` before apply (DIR-007).
- **`profile_user.yaml`** encodes operator directives (storage policies, PXE boot rules, VLAN constraints) and behavioral inferences for consistent automation.
- **VLAN toggle** on the Goalake core switch remains OFF so all cluster nodes communicate freely at Layer 2 (DIR-004).
- **Storage**: stateful databases stay on local USB SSDs on `family-pi` (DIR-001); bulk media goes to SeaweedFS S3/Filer (DIR-002).

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 12:22 UTC.*
