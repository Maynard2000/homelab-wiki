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
| `pihole` (`192.168.1.2`) | RPi 4B v1.1, no GPU | 3.7 GB | DNS / Ad-blocking |
| `sandbox` (`192.168.1.99`) | RPi 4B v1.5, no GPU | 3.7 GB | Experimentation |
| `appliance` (`192.168.1.167`) | RPi 4B v1.5, no GPU | 7.6 GB | Utility / Appliance |
| `pi4-worker-01` (`192.168.1.196`) | RPi 4B v1.1, no GPU | 3.7 GB | Edge Worker |

---

## What Each Tier Does

### Control Plane — `ai-master`

The orchestrator brain. Runs Python/FastAPI routing, tool registries, and state management. No model weights live here. It dispatches requests to the appropriate inference tier based on query complexity, manages a 4-zone KV cache architecture with thread lifecycle, and enforces a `capability_gate` for tool-call routing. Recent commits added dynamic LLM nodes, mode-aware Auto routing, and dedicated Profile/Machines tabs.

### Tier-0: Sensory & Memory — `orin-nano`

Handles all real-time I/O pipelines:

- **STT** (speech-to-text) on port `8001` — audio transcription
- **TTS** (text-to-speech) on port `8880` — voice synthesis
- **Router** on port `8085` — lightweight request routing
- **Mapper** on port `8003` — entity/namespace mapping

### Tier-1: Fast Tactician — `maynard-Z170N-Gaming-5`

Runs `llama-server` on port `8080` with **qwen2.5-coder-7b** loaded. Handles everyday coding queries, quick completions, and tactical execution at high token rates on the GTX 1080 Ti's 11 GB VRAM. Bare-metal inference (no Docker).

### Tier-2: Deep Strategist — `agx-orin`

The heavyweight reasoning node. Runs three services:

- **llama-server** on port `8080` — loaded with **Qwen4-35B-A3B-UD-IQ4_XS** (multi-part GGUF)
- **raphael-rag** on port `8002` — semantic RAG search service
- **qdrant** on port `6333` — vector database for embeddings

---

## How It's Wired Together

### Service Endpoints (from `config.py`)

| Service | Endpoint |
|:---|:---|
| LLM (local default) | `http://127.0.0.1:8080/v1` |
| Tier-1 Coder | `http://192.168.1.103:8080/v1` |
| Tier-2 Strategist | `http://192.168.1.128:8080/v1` |
| Router | `http://192.168.1.116:8085/v1` |
| STT | `http://192.168.1.116:8001/v1/audio/transcriptions` |
| TTS | `http://192.168.1.116:8880/v1/audio/speech` |
| RAG | `http://192.168.1.128:8002` |
| Vision | `http://192.168.1.128:8082/v1/chat/completions` |
| Mapper | `http://192.168.1.116:8003` |

### Data Flow

1. User request hits the orchestrator on `ai-master`.
2. The router (`orin-nano:8085`) classifies complexity and routes to Tier-1 or Tier-2.
3. Voice input flows through STT (`orin-nano:8001`) → orchestrator → inference tier → TTS (`orin-nano:8880`).
4. RAG queries hit `agx-orin:8002`, which queries Qdrant (`:6333`) for semantic context.
5. Tool calls pass through `capability_gate` with a 2-retry cap on consecutive parse/lint errors.

### Deployment

All worker services are managed via **systemd units** (e.g., `llama-server.service`, `qdrant.service`, `raphael-rag.service`) and provisioned through Ansible playbooks in `~/homelab-iac`. The `profile_infra.yaml` file declares defined vs. detected vs. future state per node, enabling drift detection. SSH access uses `~/.ssh/id_ed25519` with user `ubuntu`.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 11:48 PM EST.*
