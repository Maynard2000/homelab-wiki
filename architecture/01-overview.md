# Homelab Goals & 3-Tier Architecture — Deep Dive

## Overview

**Raphael** is a self-hosted, asymmetric, 3-tier AI homelab assistant and Infrastructure-as-Code orchestrator. Rather than running a single monolithic LLM on one machine, Raphael separates **control-plane orchestration**, **sensory/memory I/O**, **fast tactical execution**, and **deep architectural reasoning** across dedicated local hardware nodes. The entire stack runs 100% locally on the LAN and over Tailscale HTTPS—no cloud dependencies for inference, transcription, or semantic search.

The architecture promotes five core principles:

- **Zero memory & bandwidth contention** — heavy reasoning models, fast coding models, and real-time voice/embedding pipelines never compete for the same RAM or GPU memory.
- **Clean control plane** — the orchestrator runs only lightweight Python/FastAPI routing, tool registries, and state management; never heavy model weights or vector databases.
- **Reproducible IaC** — all worker services are provisioned declaratively via Ansible playbooks (`~/homelab-iac`) and inspected/committed to Git before execution.
- **Right-sized inference speed vs. depth** — everyday queries execute at high token rates on dedicated discrete VRAM, while complex planning escalates to a 35B reasoning model.
- **Local-first privacy & resilience** — voice transcription, speech synthesis, semantic RAG search, and LLM inference all remain on-premises.

---

## Node Roles & Hardware Topology

| Node (`hostname` / `IP`) | Hardware | RAM | Role |
|:---|:---|:---|:---|
| `ai-master` (`192.168.1.102`) | i5-8500T, no GPU | 15 GB | Control Plane |
| `orin-nano` (`192.168.1.116`) | Jetson Orin NX, Orin GPU | 15.3 GB | Tier-0: Sensory & Memory |
| `maynard-Z170N-Gaming-5` (`192.168.1.103`) | i7-6700K, GTX 1080 Ti | 15.1 GB | Tier-1: Fast Tactician |
| `agx-orin` (`192.168.1.128`) | Jetson AGX Orin, Orin GPU | 30 GB | Tier-2: Deep Strategist |
| `pihole` (`192.168.1.2`) | RPi 4B v1.1, no GPU | 3.7 GB | DNS / Ad-blocking |
| `sandbox` (`192.168.1.99`) | RPi 4B v1.5, no GPU | 3.7 GB | Immutable Sandbox |
| `appliance` (`192.168.1.167`) | RPi 4B v1.5, no GPU | 7.6 GB | Utility Appliance |
| `worker-01` (`192.168.1.196`) | RPi 4B v1.1, no GPU | 3.7 GB | Edge Worker |

---

## What Each Tier Does

### Control Plane — `ai-master` (`192.168.1.102`)

The brain that never touches model weights. Runs Python/FastAPI routing, tool registries, and state management. All LLM calls are proxied outward to inference nodes. Configuration lives in `config.py`, which reads environment variables and `.env` to resolve service URLs at runtime.

### Tier-0: Sensory & Memory — `orin-nano` (`192.168.1.116`)

Handles real-time I/O pipelines:

- **Speech-to-Text** — `STT_URL` at port `8001` (`/v1/audio/transcriptions`)
- **Text-to-Speech** — `TTS_URL` at port `8880` (`/v1/audio/speech`)
- **Router** — `ROUTER_URL` at port `8085` (`/v1`) for request dispatch
- **Mapper** — `MAPPER_URL` at port `8003` for entity/metadata mapping
- **Wiki host** — serves the knowledge wiki by default

### Tier-1: Fast Tactician — `maynard-Z170N-Gaming-5` (`192.168.1.103`)

Bare-metal inference node with a dedicated GTX 1080 Ti (11 GB VRAM). Runs `llama-server` on port `8080` serving **qwen2.5-coder-7b** for high-speed code generation and tactical queries. No Docker—direct systemd service for minimum overhead.

### Tier-2: Deep Strategist — `agx-orin` (`192.168.1.128`)

The heavyweight reasoning node (30 GB unified memory). Three systemd services:

- **`llama-server`** (port `8080`) — serves **Qwen4-35B-A3B-UD-IQ4_XS** for complex multi-file planning and architectural reasoning
- **`raphael-rag`** (port `8002`) — semantic RAG retrieval endpoint
- **`qdrant`** (port `6333`) — vector database for embedding storage and similarity search

---

## How It's Wired Together

### Service Discovery & Configuration

All node metadata lives in `~/homelab-iac/inventory.json` (machine-observed) and `profile_infra.yaml` (operator-authored intent). The `config.py` module resolves URLs from environment variables with sensible defaults:

| Service | Target Node | Port |
|:---|:---|:---|
| Fast LLM (`Z170N_LLM_URL`) | `maynard-Z170N-Gaming-5` | `8080` |
| Deep LLM (`ORIN_LLM_URL`) | `agx-orin` | `8080` |
| RAG (`RAG_URL`) | `agx-orin` | `8002` |
| STT (`STT_URL`) | `orin-nano` | `8001` |
| TTS (`TTS_URL`) | `orin-nano` | `8880` |
| Router (`ROUTER_URL`) | `orin-nano` | `8085` |

### Deployment & IaC Flow

1. **Inventory** — `inventory.json` is the single source of truth for node IPs, hardware specs, and Docker availability.
2. **Profile** — `profile_infra.yaml` declares defined roles, services, and expected ports per node. Drift is detected by comparing `defined` vs. `detected` states.
3. **Ansible** — Playbooks in `~/homelab-iac` provision systemd units (`llama-server.service`, `qdrant.service`, `raphael-rag.service`) on each node.
4. **Sandbox** — The `sandbox` node (`192.168.1.99`) uses an immutable overlayroot; the `reset_sandbox` tool (recently added to the mutating-tools confirmation gate) restores it to a known-good state via boot timestamp verification.

### Recent Operational Changes

- **`reset_sandbox`** is now gated behind the mutating-tools confirmation fence, passing `homelab-iac` inventory and verifying boot timestamp changes post-reset.
- **`worker-01`** was renamed from `pi4-worker-01` across telemetry metadata, triage, and inventory.
- A **180-second background hang-watchdog** is wired into task heartbeats and the ticket engine for resilience.
- Tool creation hardened with fence/think stripping and syntax retry logic.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 04:04 PM EST.*
