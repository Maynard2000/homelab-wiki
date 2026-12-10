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

## What Each Node Runs

### `ai-master` — Control Plane

The brain that routes requests. Runs the Raphael orchestrator (Python/FastAPI), PXE boot HTTP server on port **8081**, and the web UI. No GPU, no model weights—just routing logic, tool registries, and state.

### `orin-nano` — Tier-0: Sensory & Memory

Handles all real-time I/O pipelines:

- **STT** (speech-to-text) on port **8001** — `/v1/audio/transcriptions`
- **TTS** (text-to-speech) on port **8880** — `/v1/audio/speech`
- **Router** on port **8085** — `/v1` (mode-aware auto-routing)
- **Mapper** on port **8003** — entity/mapping service
- **Wiki host** — serves the knowledge base

### `maynard-Z170N-Gaming-5` — Tier-1: Fast Tactician

Dedicated discrete-VRAM inference node. Runs `llama-server` on port **8080** with **qwen2.5-coder-7b** loaded. Handles fast, everyday coding and tactical queries at high token throughput.

### `agx-orin` — Tier-2: Deep Strategist

The heavyweight reasoning node with 30 GB RAM and Orin GPU. Runs three services:

- **llama-server** on port **8080** — loaded model: `Qwen4-35B-A3B-UD-IQ4_XS` (35B reasoning model for complex planning)
- **Qdrant** on port **6333** — vector database for semantic search
- **Raphael-RAG** on port **8002** — retrieval-augmented generation service

---

## How It's Wired Together

### Service Endpoints (from `config.py`)

| Service | Endpoint |
|:---|:---|
| Local LLM (default) | `http://127.0.0.1:8080/v1` |
| Tier-1 Fast (Z170N) | `http://192.168.1.103:8080/v1` |
| Tier-2 Deep (AGX Orin) | `http://192.168.1.128:8080/v1` |
| Router (Orin Nano) | `http://192.168.1.116:8085/v1` |
| STT (Orin Nano) | `http://192.168.1.116:8001/v1/audio/transcriptions` |
| TTS (Orin Nano) | `http://192.168.1.116:8880/v1/audio/speech` |
| RAG (AGX Orin) | `http://192.168.1.128:8002` |
| Vision (AGX Orin) | `http://192.168.1.128:8082/v1/chat/completions` |
| Mapper (Orin Nano) | `http://192.168.1.116:8003` |
| PXE HTTP (ai-master) | `http://127.0.0.1:8081` |

### Data Flow

1. **User request** hits the orchestrator on `ai-master`.
2. The **Router** on `orin-nano:8085` applies mode-aware auto-routing—deciding whether a query needs fast tactical inference, deep reasoning, or tool execution.
3. **Fast queries** dispatch to `maynard-Z170N:8080` (qwen2.5-coder-7b).
4. **Complex planning** escalates to `agx-orin:8080` (Qwen4-35B).
5. **RAG lookups** hit `agx-orin:8002`, which queries Qdrant (`:6333`) for semantic context.
6. **Voice input** transcribes via `orin-nano:8001`; **voice output** synthesizes via `orin-nano:8880`.

### Deployment & IaC

All worker services are managed via **Ansible playbooks** in `~/homelab-iac`. The `profile_infra.yaml` file declares each node's roles, services, ports, and systemd units (e.g., `qdrant.service`, `raphael-rag.service`, `llama-server.service`). A three-state model tracks intent:

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 11:51 PM EST.*
