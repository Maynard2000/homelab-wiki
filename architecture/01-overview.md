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

| Tier / Role | Node | Hardware |
|:---|:---|:---|
| **Control Plane** | `ai-master` | Intel i5-8500T, 16 GB RAM |
| **Tier-0: Sensory & Memory** | `orin-nano` | Jetson Orin, 16 GB Unified, NVMe |
| **Tier-1: Fast Tactician** | `z170n` | i7-6700K, GTX 1080 Ti (11 GB VRAM) |
| **Tier-2: Deep Strategist** | `agx-orin` | Jetson AGX Orin, 32 GB Unified |
| **Edge & Gateway** | `pihole` & Workers | Pi 4/5 cluster |

### Service & Port Details

**`ai-master` (Control Plane)**
- FastAPI/Uvicorn harness at `~/lab-runner/web.py` on `:8090`
- Tool registry, Spatial Topology SVG, Ansible execution controller
- Git workspace for IaC inspection and commit-before-apply workflow

**`orin-nano` (Tier-0: Sensory & Memory Hub)**
- **STT** `:8001` — `faster-whisper` (`small.en`) with homelab vocabulary prompt
- **TTS** `:8880` — `Kokoro-82M` + Great Sage crystalline stereo DSP
- **RAG** `:8002` / `:6333` — `FastEmbed` (`BAAI/bge-small-en-v1.5`) + `Qdrant` vector DB on NVMe
- **Mapper** `:8003` — spatial/topology mapping service
- **Router** `:8085` — request routing endpoint

**`z170n` (Tier-1: Fast Tactician)**
- **LLM** `:8080` — `Qwen2.5-Coder-14B-Instruct` via `llama-server`
- 24,576 context window, `q8_0` KV cache
- Handles rapid coding, tool-calling loops, log compression, and scouting code slices

**`agx-orin` (Tier-2: Deep Strategist)**
- **LLM** `:8080` — `Qwen2.5-32B-Instruct` via `llama-server`
- 24,576 context, `q8_0` KV cache, Flash Attention, `--parallel 1`
- Complex architecture planning, root-cause diagnostics, code surgery
- **Vision** `:8082` — on-demand `Qwen2.5-VL-7B` via systemd socket activation

**`pihole` & Edge Workers**
- Pi-hole DNS, Caddy reverse proxy, Tailscale Serve HTTPS gateway
- Lightweight edge workers (`appliance`, `pi4-worker-01`, optional `sandbox`)

---

## End-to-End Request Flow

1. **Input Ingestion** — Prompts arrive via the web UI (`raphael.home`) as text, images, or voice audio. Voice audio is forwarded asynchronously to `orin-nano:8001` for transcription.
2. **Tier Selection** (`_get_active_llm`) — The control plane selects the appropriate inference tier:
   - **Tier-1 (`z170n` 14B):** Default path for fast tool-calling loops and everyday queries.
   - **Tier-2 (`agx-orin` 32B):** Escalation for complex planning, multi-file code surgery, and architectural reasoning.
3. **Sensory I/O** — RAG retrieval hits `orin-nano:8002`; TTS responses stream from `orin-nano:8880`.
4. **Response Delivery** — Results return through the FastAPI harness on `ai-master:8090`, proxied via Caddy and Tailscale Serve for mobile PWA access.

---

## Deployment & IaC Wiring

All worker services are provisioned via **Ansible playbooks** in `~/homelab-iac`. Key operational rules enforced through `profile_user.yaml`:

- Worker node deployments are performed exclusively through Ansible playbooks, verified with `--check --diff` before apply.
- IP addresses and ports are referenced as inventory variables, never hardcoded literals.
- Worker Pis boot via PXE from `pihole` with no SD cards required.
- The VLAN toggle on the core switch remains OFF so all cluster nodes communicate freely at Layer 2.

Configuration is centralized in `config.py`, which loads environment variables from `.env` and exposes typed URLs for every service endpoint. The `lint_and_heal_playbook` is wired into `scout_and_surgery` for automated infrastructure health checks, and an agnostic OpenAI slot proxy provides a unified API surface across tiers.

---

## Active Projects

| Project | Status | Scope |
|:---|:---|:---|
| Homelab AI Cluster | In Progress | Tiered inference across `ai-master`, `z170n`, `agx-orin` |
| SeaweedFS NAS | Planned | Master/Filer/Volume/S3 on 10G SFP+; diskless workers as volume nodes |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 04:54 PM EST.*
