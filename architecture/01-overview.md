# Homelab Goals & 3-Tier Architecture — Deep Dive

## Overview

**Raphael** is a self-hosted, multi-tier AI homelab assistant and Infrastructure-as-Code orchestrator. Rather than running a single monolithic LLM on one machine, Raphael separates control-plane orchestration, sensory/memory I/O, fast tactical execution, and deep architectural reasoning across dedicated local hardware nodes. The entire stack runs 100% locally on the LAN and over Tailscale HTTPS—no cloud dependencies for inference, transcription, or semantic search.

The architecture promotes five core principles:

- **Zero memory & bandwidth contention** — heavy reasoning models, fast coding models, and real-time voice/embedding pipelines never compete for the same RAM or GPU memory.
- **Clean control plane** — the orchestrator runs only lightweight Python/FastAPI routing, tool registries, and state management; never heavy model weights or vector databases.
- **Reproducible IaC** — all worker services are provisioned declaratively via Ansible playbooks (`~/homelab-iac`) and inspected/committed to Git before execution.
- **Right-sized inference speed vs. depth** — everyday queries execute at high token rates on dedicated discrete VRAM, while complex planning escalates to a 35B reasoning model.
- **Local-first privacy & resilience** — voice transcription, speech synthesis, semantic RAG search, and LLM inference all remain on-premises.

---

## Node Roles & Hardware Topology

| Node | Hardware | RAM | Role |
|:---|:---|:---|:---|
| `ai-master` (`192.168.1.102`) | i5-8500T, no GPU | 15 GB | Control Plane |
| `orin-nano` (`192.168.1.116`) | Jetson Orin NX, Orin GPU | 15.3 GB | Tier-0: Sensory & Memory |
| `maynard-Z170N-Gaming-5` (`192.168.1.103`) | i7-6700K, GTX 1080 Ti | 15.1 GB | Tier-1: Fast Tactician |
| `agx-orin` (`192.168.1.128`) | Jetson AGX Orin, Orin GPU | 30 GB | Tier-2: Deep Strategist |
| `pihole` (`192.168.1.2`) | Raspberry Pi 4B v1.1 | 3.7 GB | DNS / Ad-blocking |
| `sandbox` (`192.168.1.99`) | Raspberry Pi 4B v1.5 | 3.7 GB | Experimentation |
| `appliance` (`192.168.1.167`) | Raspberry Pi 4B v1.5 | 7.6 GB | Utility / Appliance |
| `pi4-worker-01` (`192.168.1.196`) | Raspberry Pi 4B v1.1 | 3.7 GB | Edge Worker |

---

## Service & Port Map

### Tier-2 Deep Strategist — `agx-orin` (`192.168.1.128`)

- **llama-server** on port `8080` — runs `Qwen4-35B-A3B-UD-IQ4_XS` (35B MoE reasoning model). Managed by `llama-server.service` (systemd, enabled).
- **RAG endpoint** on port `8002` — semantic search / vector retrieval for knowledge-grounded answers.
- **Vision endpoint** on port `8082` — planned vision-model inference (future role: `vision-inference`, `ml-offload`).

### Tier-1 Fast Tactician — `maynard-Z170N-Gaming-5` (`192.168.1.103`)

- **llama-server** on port `8080` — runs `qwen2.5-coder-7b` for fast code generation and tactical queries. Bare-metal inference (no Docker).

### Tier-0 Sensory & Memory — `orin-nano` (`192.168.1.116`)

- **Router LLM** on port `8085` — lightweight routing model (`qwen2.5-3b-router`) that classifies incoming requests and dispatches to the correct tier.
- **STT (Speech-to-Text)** on port `8001` — audio transcription endpoint (`/v1/audio/transcriptions`).
- **TTS (Text-to-Speech)** on port `8880` — speech synthesis endpoint (`/v1/audio/speech`).
- **Mapper** on port `8003` — entity/path mapping service.
- **Wiki host** — serves the generated knowledge base.

### Control Plane — `ai-master` (`192.168.1.102`)

- **Orchestrator** — Python/FastAPI application that routes requests, manages tool registries, and coordinates multi-tier inference. No model weights stored locally.
- **PXE HTTP** on port `8081` — network boot service for provisioning new nodes.

---

## How It's Wired Together

### Configuration Flow

All service endpoints are defined in `config.py` and resolved via environment variables (`.env`). The orchestrator on `ai-master` reads these URLs at startup:

- `ROUTER_URL` → `orin-nano:8085` (intent classification)
- `ORIN_LLM_URL` → `agx-orin:8080` (deep reasoning)
- `Z170N_LLM_URL` → `maynard:8080` (fast tactical)
- `STT_URL` / `TTS_URL` → `orin-nano:8001` / `orin-nano:8880`
- `RAG_URL` → `agx-orin:8002`
- `VISION_URL` → `agx-orin:8082`

### Request Lifecycle

1. User query arrives at the orchestrator (`ai-master`).
2. Router model on `orin-nano` classifies intent (code? reasoning? voice?).
3. Orchestrator dispatches to the appropriate tier's `llama-server`.
4. Tool calls (file ops, SSH, hardware inventory) execute via registered tools.
5. Responses stream back through the orchestrator to the user.

### Infrastructure-as-Code

All nodes are declared in `~/homelab-iac/inventory.json` and profiled in `profile_infra.yaml`. The profile tracks three states per node:

- **Defined** — operator-authored intent (authoritative).
- **Detected** — machine-observed reality (read-only, refreshed by discovery).
- **Future** — planned work (excluded from drift calculations).

Ansible playbooks provision services declaratively. Each worker runs its `llama-server` as a systemd unit, ensuring automatic restart on failure. Docker is enabled on most nodes except `maynard` and the Alpine-based appliances (`appliance`, `pi4-worker-01`), which use OpenRC init.

### Recent Architecture Additions

Per recent commits, the orchestrator now supports a **4-zone KV cache architecture** with thread lifecycle management and a context-aware `create_tool` gate. The harness caps consecutive tool parse/lint errors at 2 retries before escalating.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 10:15 AM EST.*
