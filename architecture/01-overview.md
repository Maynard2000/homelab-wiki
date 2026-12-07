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

---

## What Each Service Does (Plain English)

### Control Plane — `ai-master`

The brain that never touches model weights. A custom Python/FastAPI application (`~/lab-runner/web.py`) listens on port **8090** and handles all request routing, tool registry lookups, and state management. When a prompt arrives—text, image, or voice—it decides which tier should handle it. Voice audio is forwarded asynchronously to `orin-nano:8001` for transcription. The control plane also hosts the Ansible controller and the Git workspace (`/home/maynard/homelab-iac`), making it the single point of infrastructure truth.

### Tier-0: Sensory & Memory Hub — `orin-nano`

This Jetson Orin Nano handles everything that isn't LLM inference:

| Service | Port | What It Does |
|:---|:---|:---|
| **STT** | `:8001` | `faster-whisper` (`small.en`) with a homelab vocabulary prompt—converts spoken audio to text |
| **TTS** | `:8880` | `Kokoro-82M` with a fitted "Great Sage crystalline stereo DSP"—converts text to natural speech |
| **RAG** | `:8002` / `:6333` | `FastEmbed` (`BAAI/bge-small-en-v1.5`) embeddings + `Qdrant` vector DB on NVMe—semantic search over homelab knowledge |
| **Mapper** | `:8003` | Spatial topology mapping service |

### Tier-1: Fast Tactician — `z170n`

A dedicated discrete-GPU box running `Qwen2.5-Coder-14B-Instruct` via `llama-server` on port **8080** with 24,576 context tokens and `q8_0` KV cache quantization. The GTX 1080 Ti's ~484 GB/s bandwidth delivers high token rates for rapid coding, tool-calling loops, log compression, and scouting code slices. This is the default path for everyday queries.

### Tier-2: Deep Strategist — `agx-orin`

The AGX Orin's 32 GB unified RAM accommodates `Qwen2.5-32B-Instruct` on port **8080** (same `llama-server`, Flash Attention enabled, `--parallel 1`). This model handles complex architecture decisions, root-cause diagnostics, and multi-file code surgery. A secondary vision model (`Qwen2.5-VL-7B`) runs on-demand via a systemd socket on port **8082**.

### Edge & Gateway — `pihole`

A Raspberry Pi running **Pi-hole** (DNS + DHCP + TFTP/PXE via `pihole-FTL`), **Caddy** as a reverse proxy, and **Tailscale Serve** for HTTPS gateway access from trusted mobile devices (PWA with microphone access). Worker Pis boot via PXE from this node with no SD cards required (directive DIR-003).

---

## How It's Wired Together

### Request Flow

1. **Input** arrives at `ai-master:8090` via web UI (`raphael.home`) or Tailscale HTTPS through the Caddy/Tailscale gateway on `pihole`.
2. **Voice** is forwarded to `orin-nano:8001` (STT) for transcription.
3. **Tier selection** (`_get_active_llm`) routes to either `z170n:8080` (Tier-1, default fast path) or `agx-orin:8080` (Tier-2, escalation for complex tasks).
4. **RAG context** is retrieved from `orin-nano:8002` to augment prompts with relevant knowledge.
5. **Response** is delivered back through the control plane; optional TTS synthesis via `orin-nano:8880`.

### Configuration & Environment

All service endpoints are defined in `config.py` as environment-variable-driven URLs—never hardcoded (per directive DIR-006). Key variables include `Z170N_LLM_URL`, `ORIN_LLM_URL`, `VISION_URL`, `STT_URL`, `TTS_URL`, `RAG_URL`, and `MAPPER_URL`, each pointing to the appropriate node and port.

### Deployment & IaC

All worker node deployments are performed exclusively through Ansible playbooks in `~/homelab-iac`, verified with `--check --diff` before apply (directive DIR-007). The `ai-master` serves as the Ansible controller. Infrastructure changes are inspected and committed to Git before execution, ensuring full reproducibility and audit history.

### Storage & Networking Directives

- **Stateful databases** (PostgreSQL/Immich, SQLite metadata) stay on local USB SSDs attached to `family-pi` (DIR-001).
- **Bulk media** is stored on a SeaweedFS S3/Filer endpoint (DIR-002).
- **Worker Pis** boot via PXE from `pihole-pi`—no SD cards (DIR-003).
- **VLAN toggle** on the Goalake core switch remains OFF so all cluster nodes communicate freely at Layer 2 (DIR-004).

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 04:09 AM EST.*
