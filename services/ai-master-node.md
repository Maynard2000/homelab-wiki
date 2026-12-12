# AI Master Node — Deep Dive

## Overview

The **AI Master Node** (`ai-master`) is the **control plane** and Ansible orchestration brain of the homelab cluster. It hosts the Raphael web runner (`raphael-web`), a FastAPI-based AI agent interface, and serves as the single source of truth for infrastructure-as-code deployments via `~/homelab-iac`. It is a compact Lenovo ThinkCentre with an Intel i5-8500T (6 cores, no discrete GPU), making it a CPU-only orchestration node — all heavy AI inference is routed to GPU-equipped peers.

---

## Hardware Profile

| Component | Detail |
|-----------|--------|
| **Node** | `ai-master` (`192.168.1.102`) |
| **Chassis** | Lenovo ThinkCentre (10T8S2BC00, board 312D) |
| **CPU** | Intel Core i5-8500T @ 2.10 GHz (6c/6t, max 3.5 GHz) |
| **RAM** | 16 GB DDR4-2666 (SK Hynix, single DIMM) |
| **Storage** | 238.5 GB Lenovo NVMe 2280S SSD |
| **GPU** | Intel UHD Graphics 630 (integrated, no discrete GPU) |
| **Network** | Intel I219-V GbE (`eno1`, 1000 Mb/s) |
| **BIOS** | LENOVO M1UKT28A (2019-02-18) |

> **Upgrade path:** The second DIMM slot (`ChannelB-DIMM0`) is empty, leaving a clear path to 32 GB. There is no discrete GPU, so all AI inference workloads are routed to other nodes.

---

## Role in the Cluster

Per `ARCHITECTURE.md`, the homelab assigns each node a role slot. The AI Master Node fills the **Control Plane** slot:

| Role Slot | Hostname (`IP`) | Primary Responsibilities |
|-----------|------------------|--------------------------|
| **Control Plane** | `ai-master` (`192.168.1.102`) | Raphael control plane (`raphael-web`), Ansible controller |
| **Sensory & RAG Hub** | `orin-nano` | Triage router, STT/TTS, Qdrant + `raphael-rag`, OtterWiki, NFS |
| **Tier-1 Fast Tactician** | `maynard-Z170N-Gaming-5` | Bare-metal GPU inference (`llama-server`) |
| **Tier-2 Deep Strategist** | `agx-orin` | High-context deep reasoning, Qdrant/RAG mirror, vision/ML |

---

## What Is Installed & Configured

### 1. Raphael Web Runner (`raphael-web`)

The primary service on this node. It is a **FastAPI-based AI agent interface** that acts as the stateless control plane for the homelab. Recent commits reveal its internal architecture:

- **4-Phase State Machine:** The harness was refactored into a strict `PLAN → VALIDATE → EXECUTE → UPDATE_STATE` pipeline. Every user request passes through these phases sequentially, ensuring deterministic tool execution.
- **Tool Safety Invariant:** A policy layer (`harness_policy.MUTATING_TOOLS`) enforces safety constraints — any tool that mutates state (writes files, runs commands) is gated behind validation checks.
- **Watchdog & Ticket System:** A hardened 2-stage stall abort mechanism with ticket deduplication, max-sequence IDs, and secret redaction prevents runaway agent loops and ensures sensitive data never leaks into logs.

### 2. Ansible Controller (`~/homelab-iac`)

This node is the **single source of truth** for all infrastructure-as-code. The `homelab-iac` repository contains:

- **Playbooks** for deploying and configuring every service across the cluster (e.g., `offload-thread-state.yml` pushes thread state back to `ai-master`).
- **Inventory files** (`inventory.json`, `profile_infra.yaml`) that dynamically resolve node addresses and specs — no hardcoded IPs in playbooks.
- **Runbooks** (e.g., `service-bringup-sop.md`) codifying the standard operating procedure for deploying new services: select node → prepare directory → deploy via Ansible → start via systemd/OpenRC → verify health → commit to Git.

### 3. RAG Sync Pipeline

Recent commits show active integration with the **Retrieval-Augmented Generation** pipeline:

- `sync_rag` now includes **OtterWiki** as a knowledge source and sends deleted document paths during incremental syncs.
- **Qdrant** (vector database on `orin-nano`) is synced on every commit, keeping the knowledge base fresh.
- `rag_search` runs inline when verified lessons match, providing fast contextual retrieval without round-trips.

---

## How It Is Wired Together

### Data Flow Architecture

```
User Request
    │
    ▼
raphael-web (FastAPI, ai-master)
    │
    ├─► PLAN phase: interpret intent, select tools
    ├─► VALIDATE phase: check tool safety invariants
    ├─► EXECUTE phase: dispatch to GPU nodes
    │       ├─► maynard-Z170N-Gaming-5 (Tier-1, fast inference)
    │       └─► agx-orin (Tier-2, deep reasoning)
    ├─► UPDATE_STATE phase: persist results, sync RAG
    │
    ▼
Qdrant (orin-nano) ◄── sync_rag on every commit
OtterWiki ◄── incremental sync with deletions
```

### Deployment Pipeline

1. **Source of truth:** `~/homelab-iac` on `ai-master`
2. **Execution:** Ansible playbooks run from this node, SSH-ing into target hosts
3. **Service lifecycle:** systemd units on Linux nodes, OpenRC on Alpine-based containers
4. **Verification:** Health checks + log review per the service bringup SOP
5. **Post-deploy:** Git commit + wiki update

### Key Ports & Connections

- `eno1` at 1000 Mb/s provides the backbone link to the cluster
- `raphael-web` exposes its FastAPI endpoint for agent interactions
- Thread state is pushed back to `ai-master` via Ansible `lineinfile` tasks (per `offload-thread-state.yml`)
- RAG sync communicates with Qdrant on `orin-nano`

---

## Why CPU-Only Is Fine Here

The AI Master Node deliberately avoids GPU workloads. Its 6-core i5-8500T handles:

- **Orchestration logic** (state machine, tool dispatch, ticket management)
- **Ansible playbook execution** (I/O-bound, not compute-bound)
- **FastAPI request handling** (lightweight async work)

All heavy lifting — LLM inference, vision processing, embedding generation — is offloaded to `maynard-Z170N-Gaming-5` and `agx-orin`, which have dedicated GPUs. This separation keeps the control plane responsive and stable even under inference load.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **IaC** | Infrastructure as Code | The entire cluster is defined in `~/homelab-iac` — no manual server config. Every change is version-controlled and reproducible. |
| **RAG** | Retrieval-Augmented Generation | The AI agent retrieves relevant documents from Qdrant before answering, grounding responses in your actual homelab knowledge base. |
| **STT** | Speech-to-Text | Runs on `orin-nano`, converting voice input to text for the agent pipeline. |
| **TTS** | Text-to-Speech | Runs on `orin-nano`, converting agent responses back to audio output. |
| **NFS** |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 04:39 AM EST.*
