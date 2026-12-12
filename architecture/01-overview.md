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
| `sandbox` (`192.168.1.99`) | Raspberry Pi 4B, no GPU | 3.7 GB | Isolated Testing |
| `appliance` (`192.168.1.167`) | Raspberry Pi 4B, no GPU | 7.6 GB | Utility / Edge |
| `worker-01` (`192.168.1.196`) | Raspberry Pi 4B, no GPU | 3.7 GB | General Worker |

---

## The Three Inference Tiers

### Tier-0 — Sensory & Memory (`orin-nano`)

The Orin Nano handles all **non-LLM AI workloads**: speech-to-text (STT), text-to-speech (TTS), embeddings for RAG, and the router/triage model. It runs a lightweight 3B instruction model for fast routing decisions.

- **STT** — `:8001/v1/audio/transcriptions` (Whisper-compatible)
- **TTS** — `:8880/v1/audio/speech`
- **Router/Triage** — `:8085/v1` (Qwen2.5-3B-Instruct-Q4_K_M)
- **Mapper** — `:8003` (wiki/mapper service)

### Tier-1 — Fast Tactician (`maynard-Z170N-Gaming-5`)

The GTX 1080 Ti runs a **coding-focused model** for everyday tactical queries, code generation, and quick answers.

- **llama-server** — `:8080/v1` running `qwen2.5-coder-7b`
- systemd unit: `llama-server.service`
- Bare-metal deployment (no Docker) for maximum VRAM utilization

### Tier-2 — Deep Strategist (`agx-orin`)

The AGX Orin's 30 GB unified memory hosts the **large reasoning model** for complex planning, multi-step architecture decisions, and deep analysis.

- **llama-server** — `:8080/v1` running `Qwen4-35B-A3B-UD-IQ4_XS` (MoE architecture)
- **Qdrant** — `:6333` (vector database for semantic search)
- **Raphael-RAG** — `:8002` (RAG orchestration service)
- systemd units: `llama-server.service`, `qdrant.service`, `raphael-rag.service`

---

## Control Plane (`ai-master`)

The `ai-master` node runs **no model weights**. It hosts:

- **Raphael Runner** — the Python/FastAPI orchestrator with a 4-phase state machine (PLAN → VALIDATE → EXECUTE → UPDATE_STATE)
- **Tool Registry** — dynamic tool discovery and safety-gated execution
- **Wiki Planner** — automated documentation generation via `_wiki_planner.py`
- **RAG Sync** — incremental document sync to Qdrant on every commit (`sync_rag`)
- **Capability Gate** — determines which tier handles each request

Configuration lives in `config.py` with environment variable overrides via `.env`.

---

## Data Flow & Wiring

1. **User request** arrives at `ai-master` (FastAPI or voice via Tailscale)
2. **Router triage** on `orin-nano:8085` classifies complexity
3. Simple queries → `maynard-Z170N:8080` (Tier-1, fast)
4. Complex queries → `agx-orin:8080` (Tier-2, deep)
5. RAG context retrieved from `agx-orin:8002` → Qdrant `:6333`
6. Voice I/O handled entirely on `orin-nano` (STT `:8001`, TTS `:8880`)

All inter-node communication uses HTTP on the LAN (`192.168.1.0/24`). Services are managed via **systemd** (Ubuntu nodes) or **openrc** (Alpine nodes). Docker is available on most nodes but not required for inference servers.

---

## IaC & Deployment

All provisioning is declarative via Ansible playbooks in `~/homelab-iac`:

- `profile_infra.yaml` — defines node roles, services, ports, and drift detection
- `inventory.json` — machine-discovered hardware specs (auto-refreshed)
- State semantics: **defined** (operator intent), **detected** (observed reality), **future** (planned work)

Drift is calculated by comparing defined vs. detected states. Future entries are excluded from drift calculations.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA | Meaning | Why It Matters Here |
|:---|:---|:---|
| IaC | Infrastructure as Code | All services are declaratively provisioned via Ansible, not manually configured |
| RAG | Retrieval-Augmented Generation | Raphael retrieves context from Qdrant before generating responses |
| STT | Speech-to-Text | Voice input transcribed on `orin-nano:8001` |
| TTS | Text-to-Speech | Voice output synthesized on `orin-nano:8880` |
| MoE | Mixture of Experts

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 06:06 AM EST.*
