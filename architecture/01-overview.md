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
| `pihole` (`192.168.1.2`) | RPi 4B v1.1, no GPU | 3.7 GB | DNS / Ad-blocking |
| `sandbox` (`192.168.1.99`) | RPi 4B v1.5, no GPU | 3.7 GB | Experimentation |
| `appliance` (`192.168.1.167`) | RPi 4B v1.5, no GPU | 7.6 GB | Utility / Appliance |
| `worker-01` (`192.168.1.196`) | RPi 4B v1.1, no GPU | 3.7 GB | Edge Worker |

---

## The Three Inference Tiers

### Tier-0 — Sensory & Memory (`orin-nano`)

The Orin Nano handles all **non-LLM I/O**: speech-to-text (STT), text-to-speech (TTS), semantic search embeddings, wiki mapping, and the router/triage layer.

- **STT** — `:8001/v1/audio/transcriptions` (Whisper-class model)
- **TTS** — `:8880/v1/audio/speech`
- **Router/Triage** — `:8085/v1` — classifies incoming requests and routes them to the correct tier
- **Mapper** — `:8003` — wiki/document mapping service
- **Local LLM** — `Qwen2.5-3B-Instruct-Q4_K_M.gguf` for lightweight tasks

### Tier-1 — Fast Tactician (`maynard-Z170N-Gaming-5`)

The GTX 1080 Ti runs a fast coding model for everyday queries, code generation, and tactical execution.

- **Model**: `qwen2.5-coder-7b` served via `llama-server` on `:8080`
- **Role**: `tier-1-fast-tactician`, `bare-metal-inference`
- **No Docker** — runs directly on bare-metal Ubuntu for maximum VRAM utilization

### Tier-2 — Deep Strategist (`agx-orin`)

The AGX Orin's 30 GB unified memory hosts the largest reasoning model for complex planning, multi-step architecture decisions, and deep analysis.

- **Model**: `Qwen4-35B-A3B-UD-IQ4_XS` (Mixture-of-Experts, 35B params, ~4B active) on `:8080`
- **Qdrant** vector DB on `:6333` — semantic search backend
- **Raphael-RAG** service on `:8002` — retrieval-augmented generation pipeline
- **Future**: vision-inference, ML-offload workloads

---

## Control Plane (`ai-master`)

The `ai-master` node runs **no model weights**. It hosts:

- **Raphael Runner** — the Python/FastAPI orchestrator with a 4-phase state machine (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`)
- **Tool Registry** — registers and dispatches mutating and read-only tools
- **Wiki Planner** (`_wiki_planner.py`) — discovers wiki subjects, queries RAG, and curates documentation
- **RAG Sync** (`sync_rag`) — incremental document sync to Qdrant on every commit, including OtterWiki paths
- **Capability Gate** — determines which tier can handle a request based on model availability and task complexity

---

## Data Flow & Wiring

```
User Request
    │
    ▼
ai-master (Runner / FastAPI)
    │
    ├─► orin-nano:8085 (Router/Triage) ──► classify intent
    │
    ├─► agx-orin:8002 (RAG) ──► semantic context retrieval
    │
    ├─► maynard:8080 (Tier-1 LLM) ──► fast tactical response
    │
    └─► agx-orin:8080 (Tier-2 LLM) ──► deep reasoning response
```

All services are managed via **systemd units** (or openrc on Alpine nodes) and provisioned through **Ansible playbooks** in `~/homelab-iac`. The `profile_infra.yaml` file declares desired state per node; discovery refreshes detected state; drift is computed automatically.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|:---|:---|:---|
| **IaC** | Infrastructure as Code | All node configs are declarative YAML/JSON in Git—no hand-editing servers |
| **RAG** | Retrieval-Augmented Generation | Raphael fetches relevant documents from Qdrant before answering, grounding responses in local knowledge |
| **STT** | Speech-to-Text | Converts voice input to text on `orin-nano:8001` |
| **TTS** | Text-to-Speech | Synthesizes voice responses on `orin-nano:8880` |
| **VRAM** | Video RAM | Dedicated GPU memory; Tier-1 uses discrete VRAM (1080 Ti), Tier-2 uses unified memory (AGX Orin) |
| **MoE** | Mixture of Experts | The Qwen4-35B-A3B model activates only ~4B params per token, fitting

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 10:31 PM EST.*
