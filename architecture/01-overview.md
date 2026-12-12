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
| `pihole` (`192.168.1.2`) | Raspberry Pi 4, no GPU | 3.7 GB | DNS / Ad-blocking |
| `sandbox` (`192.168.1.99`) | Raspberry Pi 4, no GPU | 3.7 GB | Isolated Testing |
| `appliance` (`192.168.1.167`) | Raspberry Pi 4, no GPU | 7.6 GB | Utility / Edge |
| `worker-01` (`192.168.1.196`) | Raspberry Pi 4, no GPU | 3.7 GB | General Worker |

---

## The Three Inference Tiers

### Tier-0 — Sensory & Memory (`orin-nano`, `192.168.1.116`)

The Jetson Orin NX handles all **non-LLM I/O**: speech-to-text (STT), text-to-speech (TTS), the RAG mapper, and the router triage endpoint. It runs a small 3B model for lightweight tasks.

- **STT** — `:8001/v1/audio/transcriptions` (Whisper-compatible)
- **TTS** — `:8880/v1/audio/speech`
- **Mapper** — `:8003` (document/wiki indexing)
- **Router Triage** — `:8085/v1` (capability gate, request classification)
- **Local LLM** — `Qwen2.5-3B-Instruct-Q4_K_M.gguf`

### Tier-1 — Fast Tactician (`maynard-Z170N-Gaming-5`, `192.168.1.103`)

The GTX 1080 Ti (11 GB discrete VRAM) runs a **coding-focused 7B model** for rapid, tactical code generation and file edits. This is the "hands" tier—fast token throughput, low latency.

- **llama-server** — `:8080/v1` running `qwen2.5-coder-7b`
- Bare-metal deployment (no Docker) for maximum VRAM utilization

### Tier-2 — Deep Strategist (`agx-orin`, `192.168.1.128`)

The Jetson AGX Orin (30 GB unified memory) hosts the **35B reasoning model** for complex planning, architecture decisions, and multi-step problem solving. It also runs the vector database and RAG API.

- **llama-server** — `:8080/v1` running `Qwen4-35B-A3B-UD-IQ4_XS` (MoE architecture)
- **Qdrant** — `:6333` (vector similarity search)
- **Raphael-RAG** — `:8002` (semantic retrieval API)

---

## Control Plane (`ai-master`, `192.168.1.102`)

The `ai-master` node runs **no model weights**. It hosts:

- **Raphael Runner** — the Python/FastAPI orchestrator that receives user requests, routes them through the capability gate, and dispatches to the appropriate tier.
- **4-Phase State Machine** — every request flows through `PLAN → VALIDATE → EXECUTE → UPDATE_STATE`, ensuring tool safety and preventing runaway mutations.
- **Tool Registry** — declarative list of allowed tools with safety invariants synced to `harness_policy.MUTATING_TOOLS`.
- **Wiki Planner** — automated documentation generation triggered by Git commits.

---

## Data Flow & Wiring

```
User Request
    │
    ▼
ai-master (Runner, :8080)
    │
    ├─► orin-nano:8085 (Router Triage / Capability Gate)
    │       │
    │       ├─► maynard:8080 (Tier-1: fast code)
    │       ├─► agx-orin:8080 (Tier-2: deep reasoning)
    │       └─► orin-nano local (Tier-0: lightweight)
    │
    ├─► agx-orin:8002 (RAG search)
    │       └─► agx-orin:6333 (Qdrant vectors)
    │
    ├─► orin-nano:8001 (STT)
    ├─► orin-nano:8880 (TTS)
    └─► orin-nano:8003 (Mapper / Wiki sync)
```

All services are managed via **systemd units** on each node. Ansible playbooks in `~/homelab-iac` define desired state; `profile_infra.yaml` tracks defined vs. detected vs. future roles per node with drift detection.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|:---|:---|:---|
| IaC | Infrastructure as Code | All node configs are declarative YAML/JSON in Git—reproducible, auditable |
| RAG | Retrieval-Augmented Generation | Raphael searches Qdrant vectors before answering, grounding responses in local docs |
| STT | Speech-to-Text | Converts voice input to text on orin-nano before LLM processing |
| TTS | Text-to-Speech | Synthesizes spoken responses on orin

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 02:17 AM EST.*
