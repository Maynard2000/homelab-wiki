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
| `appliance` (`192.168.1.167`) | RPi 4B v1.5, no GPU | 7.6 GB | Edge Appliance |
| `worker-01` (`192.168.1.196`) | RPi 4B v1.1, no GPU | 3.7 GB | Edge Worker |

---

## What Each Tier Does

### Control Plane — `ai-master` (`192.168.1.102`)

The brain that never touches model weights. Runs **Python/FastAPI** routing, tool registries, and state management. All LLM calls are proxied outward to the inference tiers. Configuration lives in `config.py`, which reads environment variables for every downstream endpoint.

### Tier-0: Sensory & Memory — `orin-nano` (`192.168.1.116`)

Handles real-time I/O pipelines:

- **Speech-to-Text** on port `8001` (`/v1/audio/transcriptions`)
- **Text-to-Speech** on port `8880` (`/v1/audio/speech`)
- **Router** on port `8085` (`/v1`) — lightweight request dispatcher
- **Mapper** on port `8003` — semantic mapping service

### Tier-1: Fast Tactician — `maynard-Z170N-Gaming-5` (`192.168.1.103`)

Bare-metal inference node with a dedicated **GTX 1080 Ti**. Runs `llama-server` on port `8080` serving **qwen2.5-coder-7b** for high-speed code generation and tactical queries. No Docker—direct hardware access for maximum throughput.

### Tier-2: Deep Strategist — `agx-orin` (`192.168.1.128`)

The heavyweight reasoning node (30 GB unified memory, Orin GPU). Three systemd services:

- **`llama-server.service`** (port `8080`) — serves **Qwen4-35B-A3B-UD-IQ4_XS** for complex planning and multi-file code surgery
- **`raphael-rag.service`** (port `8002`) — semantic RAG retrieval endpoint
- **`qdrant.service`** (port `6333`) — vector database backing the RAG pipeline

### Infrastructure Nodes

- **`pihole`** (`192.168.1.2`) — network-wide DNS and ad-blocking (Docker-enabled)
- **`sandbox`** (`192.168.1.99`) — immutable overlayroot environment for safe tool execution; supports `reset_sandbox` for clean-state recovery
- **`appliance`** (`192.168.1.167`) — Alpine Linux edge appliance (OpenRC init)
- **`worker-01`** (`192.168.1.196`) — lightweight edge worker (Alpine, OpenRC)

---

## How It's Wired Together

### Deployment

All worker services are provisioned via **Ansible playbooks** in `~/homelab-iac`. The `inventory.json` file is the single source of truth for node addresses, hardware specs, and service definitions. The `profile_infra.yaml` tracks defined vs. detected state per node, enabling drift detection.

### Data Flow

1. User request hits **`ai-master`** (FastAPI control plane)
2. Control plane routes to the appropriate tier:
   - Voice input → `orin-nano:8001` (STT)
   - Fast code/query → `maynard-Z170N:8080` (qwen2.5-coder-7b)
   - Deep reasoning → `agx-orin:8080` (Qwen4-35B)
   - RAG lookup → `agx-orin:8002` → `qdrant:6333`
   - Vision → `agx-orin:8082`
3. Response flows back through the control plane for tool execution or TTS output

### Recent Operational Additions

- **`reset_sandbox`** tool added to the mutating-tools confirmation gate, using `homelab-iac` inventory to verify boot timestamp changes after overlayroot reset
- **180s background hang-watchdog** wired into task heartbeats and the ticket engine
- **`worker-01`** renamed from `pi4-worker-01` across telemetry, triage, and inventory

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 05:05 AM EST.*
