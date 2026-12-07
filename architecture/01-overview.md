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
| **Control Plane** | `ai-master` (`192.168.1.102`) | i5-8500T, 15 GB RAM |
| **Tier-0: Sensory & Memory** | `orin-nano` (`192.168.1.116`) | Jetson Orin NX, 15.3 GB |
| **Tier-1: Fast Tactician** | `maynard-Z170N-Gaming-5` (`192.168.1.103`) | i7-6700K, GTX 1080 Ti |
| **Tier-2: Deep Strategist** | `agx-orin` (`192.168.1.128`) | Jetson AGX Orin, 30 GB |
| **DNS / Ad-block** | `pihole` (`192.168.1.2`) | Pi 4B, 3.7 GB RAM |
| **Sandbox** | `sandbox` (`192.168.1.99`) | Pi 4B, 3.7 GB RAM |
| **Appliance** | `appliance` (`192.168.1.167`) | Pi 4B, 7.6 GB RAM |
| **Worker** | `pi4-worker-01` (`192.168.1.196`) | Pi 4B, 3.7 GB RAM |

> **Note:** `agx-orin` is currently **offline** per the latest inventory snapshot (2026-12-07).

---

## What Each Node Runs & Why

### Control Plane — `ai-master` (`192.168.1.102`)

The brain that routes requests. Runs a lightweight Python/FastAPI application (configured via `config.py`) that never loads model weights itself. It dispatches:

- **Fast coding queries** → `maynard-Z170N-Gaming-5` on port `8080` (model: `qwen2.5-coder-7b`)
- **Deep reasoning** → `agx-orin` on port `8080` (model: `Qwen4-35B-A3B-UD-IQ4_XS`)
- **Voice I/O, RAG, vision** → `orin-nano` (multiple ports, see below)

OS: Ubuntu 26.04.1 LTS · Docker enabled · systemd init.

### Tier-0: Sensory & Memory — `orin-nano` (`192.168.1.116`)

Handles all real-time I/O pipelines. Services (from `config.py`):

- **Router** — port `8085` (`ROUTER_URL`) — request routing / model selection
- **STT (Speech-to-Text)** — port `8001` (`STT_URL`) — voice transcription
- **TTS (Text-to-Speech)** — port `8880` (`TTS_URL`) — speech synthesis
- **RAG** — port `8002` (`RAG_URL`) — semantic retrieval / vector search
- **Mapper** — port `8003` (`MAPPER_URL`) — topology & service mapping
- **Wiki host** — default `WIKI_HOST` points here

OS: Ubuntu 22.04.5 LTS · Docker enabled · aarch64.

### Tier-1: Fast Tactician — `maynard-Z170N-Gaming-5` (`192.168.1.103`)

Bare-metal inference node with discrete GPU VRAM. Runs `llama-server` on port `8080` serving `qwen2.5-coder-7b` for high-speed code generation and tool-loop execution. No Docker—direct systemd service.

OS: Ubuntu 26.04.1 LTS · systemd init.

### Tier-2: Deep Strategist — `agx-orin` (`192.168.1.128`)

Runs `llama-server` on port `8080` serving `Qwen4-35B-A3B-UD-IQ4_XS` (a 32B-class reasoning model split across two GGUF shards). Also exposes a vision endpoint on port `8082` (`VISION_URL`). Currently **offline**.

OS: Ubuntu 22.04.5 LTS · Docker enabled · systemd init.

---

## How It's Wired Together

### Data Flow

1. User request hits `ai-master` (FastAPI control plane).
2. `ai-master` classifies intent and routes to the appropriate backend:
   - Code/tool tasks → `Z170N_LLM_URL` (`http://192.168.1.103:8080/v1`)
   - Deep reasoning → `ORIN_LLM_URL` (`http://192.168.1.128:8080/v1`)
   - Voice input → `STT_URL` (`http://192.168.1.116:8001/v1/audio/transcriptions`)
   - Voice output → `TTS_URL` (`http://192.168.1.116:8880/v1/audio/speech`)
   - Semantic search → `RAG_URL` (`http://192.168.1.116:8002`)
   - Vision → `VISION_URL` (`http://192.168.1.128:8082/v1/chat/completions`)
3. Responses stream back through `ai-master` to the user.

### Deployment & IaC

All worker services are provisioned via **Ansible playbooks** in `~/homelab-iac`. The `profile_infra.yaml` file declares each node's roles, services, and expected state (defined vs. detected vs. future). A `lint_and_heal_playbook` is wired into `scout_and_surgery` for automated drift detection and remediation. An agnostic OpenAI slot proxy allows model-agnostic routing.

Each node's `llama-server` runs as a **systemd unit** (`llama-server.service`, state: enabled), ensuring models survive reboots without manual intervention.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 04:57 PM EST.*
