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
| **Tier-1 Fast Tactician** | `maynard-Z170N-Gaming-5` | Bare-metal GPU inference (`llama-server`) for fast code & ops tasks |
| **Tier-2 Deep Strategist** | `agx-orin` | High-context deep reasoning (`llama-server`), Qdrant/RAG mirror, vision/ML offload |

---

## What Is Installed & Configured

### 1. Raphael Web Runner (`raphael-web`)

The primary service on this node. It is a **FastAPI-based AI agent interface** that acts as the conversational and orchestration front-end for the entire homelab. It receives user prompts, dispatches tool calls, and coordinates with downstream inference nodes.

### 2. Ansible Controller (`~/homelab-iac`)

The `homelab-iac` repository lives here and drives all cluster provisioning. Key playbooks and automation include:

- **Service bring-up SOP** — standardized playbook-driven deployment (`playbooks/<service>.yml`)
- **Offload thread state** — `offload-thread-state.yml` manages state synchronization back to `ai-master`
- **RAG sync** — `sync_rag` scripts push document changes (including OtterWiki) to Qdrant on every commit
- **Inventory resolution** — live addresses and specs resolve dynamically from `inventory.json` and `profile_infra.yaml`

### 3. Harness & Agent Policy Engine

Recent commits reveal a sophisticated **4-phase state machine** governing how the AI agent executes tasks:

- **PLAN → VALIDATE → EXECUTE → UPDATE_STATE**
- A **tool safety invariant** is synced with `harness_policy.MUTATING_TOOLS`, ensuring destructive operations are gated
- A **watchdog** with 2-stage stall abort prevents runaway agent loops
- **Ticket dedup** and **max-seq IDs** manage task tracking without duplicates
- **Secret redaction** ensures sensitive data is stripped from logs and outputs

### 4. RAG Pipeline Integration

The node participates in the **Retrieval-Augmented Generation** pipeline:

- `sync_rag` sends deleted document paths during incremental syncs
- OtterWiki content is included in `sync_rag` and synced to Qdrant on every commit
- `rag_search` runs inline when verified lessons match, keeping responses grounded

---

## How It Is Wired Together

### Data Flow

1. **User prompt** arrives at `raphael-web` (FastAPI endpoint on `ai-master`).
2. The **harness state machine** plans the task, validates tool safety, then executes.
3. **Inference requests** are routed to GPU nodes (`maynard-Z170N-Gaming-5` or `agx-orin`) via `llama-server` endpoints — `ai-master` does not run inference locally.
4. **RAG lookups** query Qdrant (hosted on `orin-nano`) for relevant context before generation.
5. **State updates** flow back to `ai-master` via the offload-thread-state mechanism.

### Deployment Model

All services are deployed via **Ansible playbooks** from `~/homelab-iac`:

- Each service gets a directory on the target node (e.g., `/opt/<service>`)
- Playbooks handle deployment, systemd unit creation, and enablement
- Post-deployment: health checks, log review, git commit, and wiki update

### Network

- Single GbE interface (`eno1`) at 1000 Mb/s
- MAC: `e8:6a:64:e8:3f:5b`
- All inter-node communication flows through this interface

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **IaC** | Infrastructure as Code | The entire cluster is provisioned from `~/homelab-iac` — no manual config drift |
| **RAG** | Retrieval-Augmented Generation | Grounds AI responses in homelab documentation via Qdrant vector search |
| **STT** | Speech-to-Text | Hosted on `orin-nano`, converts voice input for the AI pipeline |
| **TTS** | Text-to-Speech | Hosted on `orin-nano`, enables voice output from the AI |
| **NFS** | Network File System | Shared storage served by `orin-nano` for cross-node file access |
| **NVMe** | Non-Volatile Memory Express | Fast SSD protocol on this node's 238.5 GB boot drive |
| **GbE** | Gigabit Ethernet | The 1 Gb/s network link carrying all cluster traffic |
| **API** | Application Programming Interface | `raphael-web` exposes a FastAPI REST interface for agent interaction |
| **RAM** | Random Access Memory | 16 GB DDR4 — upgradeable to 32 GB via empty DIMM slot |
| **DIMM** | Dual In-line Memory Module | Physical RAM stick; one slot free for expansion |
| **VGA** | Video Graphics Array | Integrated display output (UHD 630) — not used for AI inference |
| **PXE** | Preboot Execution Environment | Network boot protocol (relevant for future bare-metal provisioning) |
| **SOP** | Standard Operating Procedure | Documented runbook for consistent service deployment |
| **KV-cache** | Key-Value Cache | In LLM inference, stores attention keys/values for faster generation — runs on GPU nodes, not here |
| **OOM** | Out of Memory | Critical

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 12:49 AM EST.*
