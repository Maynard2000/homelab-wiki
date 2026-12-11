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

| Node (`hostname` (`IP`)) | Hardware | RAM | Role |
|:---|:---|:---|:---|
| `ai-master` (`192.168.1.102`) | i5-8500T, no GPU | 15 GB | Control Plane |
| `orin-nano` (`192.168.1.116`) | Jetson Orin NX, Orin GPU | 15.3 GB | Tier-0: Sensory & Memory |
| `maynard-Z170N-Gaming-5` (`192.168.1.103`) | i7-6700K, GTX 1080 Ti | 15.1 GB | Tier-1: Fast Tactician |
| `agx-orin` (`192.168.1.128`) | Jetson AGX Orin, Orin GPU | 30 GB | Tier-2: Deep Strategist |
| `pihole` (`192.168.1.2`) | Raspberry Pi 4B, no GPU | 3.7 GB | DNS / Ad-blocking |
| `sandbox` (`192.168.1.99`) | Raspberry Pi 4B, no GPU | 3.7 GB | Experimentation |
| `appliance` (`192.168.1.167`) | Raspberry Pi 4B, no GPU | 7.6 GB | Edge Appliance |
| `worker-01` (`192.168.1.196`) | Raspberry Pi 4B, no GPU | 3.7 GB | General Worker |

---

## The 3-Tier Inference Architecture

Each tier runs a dedicated `llama-server` instance serving a specific model class, isolated on its own hardware:

### Tier-0 — Sensory & Memory (`orin-nano`)

- **Model:** `Qwen2.5-3B-Instruct-Q4_K_M.gguf` on port `8085` (router/triage)
- **Services:** STT (port `8001`), TTS (port `8880`), Mapper (port `8003`)
- **Purpose:** Handles voice transcription, speech synthesis, router triage, and context mapping. Lightweight enough to run real-time audio pipelines without blocking inference.

### Tier-1 — Fast Tactician (`maynard-Z170N-Gaming-5`)

- **Model:** `qwen2.5-coder-7b` on port `8080`
- **Hardware:** GTX 1080 Ti discrete VRAM (11 GB)
- **Purpose:** High-speed code generation and tactical queries. Dedicated discrete VRAM means zero contention with other workloads.

### Tier-2 — Deep Strategist (`agx-orin`)

- **Model:** `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` on port `8080`
- **Services:** Qdrant vector DB (port `6333`), Raphael-RAG (port `8002`)
- **Purpose:** Complex multi-step planning, architectural reasoning, and RAG-augmented deep analysis. 30 GB unified memory accommodates the 35B MoE model.

---

## Control Plane (`ai-master`)

The `ai-master` node runs **no model weights**. It hosts:

- **Raphael Runner** — Python/FastAPI orchestrator with a 4-phase state machine: `PLAN → VALIDATE → EXECUTE → UPDATE_STATE`
- **Router Triage** — classifies incoming queries and dispatches to the correct tier
- **Tool Registry** — manages available tools and their invocation schemas
- **Wiki Planner** — auto-generates and curates documentation pages

Configuration flows through `config.py` and `.env`, with all service URLs resolved from environment variables pointing to the appropriate tier endpoints.

---

## Data Flow & Wiring

1. **User query** arrives at `ai-master` control plane
2. **Router triage** (`orin-nano:8085`) classifies complexity
3. **Fast-path queries** (OOM, incidents, lessons) route directly to `rag_search`
4. **Simple tactical queries** → `maynard-Z170N:8080` (Tier-1)
5. **Deep reasoning** → `agx-orin:8080` (Tier-2)
6. **RAG pipeline** queries Qdrant (`agx-orin:6333`) via `raphael-rag` (`agx-orin:8002`)
7. **Voice I/O** handled entirely on `orin-nano` (STT `:8001`, TTS `:8880`)

All nodes communicate over the LAN via HTTP. SSH key-based auth (`SSH_USER`, `SSH_KEY_PATH`) enables Ansible provisioning from the control plane.

---

## Deployment & IaC

- **Ansible playbooks** in `~/homelab-iac` define all services declaratively
- **`profile_infra.yaml`** tracks defined vs. detected state per node, with drift detection
- **`inventory.json`** is the machine-observed source of truth, refreshed by discovery
- **systemd units** manage all services (`qdrant.service`, `llama-server.service`, `raphael-rag.service`)
- **Git commits** trigger `sync_rag` and Qdrant re-indexing, keeping semantic search current

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Meaning | Why It Matters Here |
|:---|:---|:---|
| IaC | Infrastructure as Code | All node provisioning is declarative via Ansible YAML—no manual SSH config |
| RAG | Retrieval-Augmented Generation | Qdrant + raphael-rag give the LLM access to indexed homelab knowledge |
| STT | Speech-to-Text | Voice transcription runs on orin-nano (`:8001`) |
| TTS | Text-to-Speech | Speech synthesis runs on orin-nano (`:8880`) |
| MoE | Mixture of Experts | Qwen4-35B-A3B uses MoE architecture—only 3B active params despite 35B total |
| OOM | Out of Memory | Fast-path routing catches OOM queries for instant incident response |
|

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 11:40 PM EST.*
