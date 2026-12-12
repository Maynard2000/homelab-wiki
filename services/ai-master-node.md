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

The primary AI agent interface. It is a **FastAPI** application that exposes an HTTP API for conversational AI interactions. Key characteristics:

- **Stateless design** — the control plane holds no persistent model weights; inference is offloaded to GPU nodes.
- **4-Phase State Machine** — recent refactoring extracted a strict execution pipeline:
  - **PLAN** → interpret user intent and select tools
  - **VALIDATE** → check tool safety invariants against `harness_policy.MUTATING_TOOLS`
  - **EXECUTE** → run the selected action
  - **UPDATE_STATE** → persist results and context
- **Tool Safety Invariant** — a hard guard that cross-references every tool call against the `MUTATING_TOOLS` policy list before execution, preventing unintended side effects.

### 2. Ansible Controller (`~/homelab-iac`)

The entire homelab is managed as **Infrastructure as Code (IaC)**. The `homelab-iac` repository contains:

- **`inventory.json`** and **`profile_infra.yaml`** — dynamic node addresses and specs (referenced as `DIR-006`)
- **Playbooks** — e.g., `offload-thread-state.yml` pushes thread state back to `ai-master`
- **Runbooks** — e.g., `service-bringup-sop.md` defines the standard operating procedure for deploying new services

### 3. RAG Sync Pipeline

Recent commits show an active **Retrieval-Augmented Generation** sync workflow:

- `sync_rag` now includes **OtterWiki** as a knowledge source
- Deleted document paths are sent during incremental sync to keep the vector store clean
- Qdrant is synced on every commit
- `rag_search` runs inline when verified lessons match, reducing latency

### 4. Watchdog & Ticket System

Hardened in recent commits with:

- **2-stage stall abort** — detects and recovers from hung operations
- **Ticket deduplication** — prevents duplicate issue creation
- **Max-seq IDs** — monotonically increasing ticket identifiers
- **Secret redaction** — sensitive data is scrubbed from logs and tickets

---

## How It Is Wired Together

### Deployment Flow

1. **Source of truth** — `~/homelab-iac` on `ai-master` holds all playbooks, inventory, and profiles.
2. **Ansible execution** — playbooks are run from `ai-master` targeting remote nodes via SSH.
3. **Service bring-up SOP** — new services follow a standard path: select node → create `/opt/<service>` → deploy via Ansible playbook → start via systemd/OpenRC → verify health → commit to Git → update wiki.
4. **Thread state offload** — `offload-thread-state.yml` uses `lineinfile` to push state back to `ai-master`, ensuring the control plane stays current.

### Data Flow Summary

- **User request** → `raphael-web` (FastAPI) on `ai-master`
- **Intent routing** → triage router on `orin-nano`
- **Inference** → GPU nodes (`maynard-Z170N-Gaming-5` or `agx-orin`)
- **RAG retrieval** → Qdrant on `orin-nano` (mirrored on `agx-orin`)
- **Knowledge sync** → `sync_rag` pulls from OtterWiki, pushes to Qdrant on every commit
- **IaC changes** → Ansible playbooks from `ai-master` → remote nodes

### Network

The node uses a single GbE interface (`eno1`, Intel I219-V, MAC `e8:6a:64:e8:3f:5b`) at 1000 Mb/s. All inter-node traffic (inference offload, RAG sync, Ansible SSH) flows through this link.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **IaC** | Infrastructure as Code | The entire homelab is defined in `~/homelab-iac`; changes are version-controlled and reproducible |
| **RAG** | Retrieval-Augmented Generation | `sync_rag` keeps the vector store fresh so AI responses are grounded in current knowledge |
| **STT** | Speech-to-Text | Hosted on `orin-nano`; converts voice input to text for the AI pipeline |
| **TTS** | Text-to-Speech | Hosted on `orin-nano`; converts AI responses to audio output |
| **NFS** | Network File System | `orin-nano` exports shared storage consumed by other nodes |
| **GPU** | Graphics Processing Unit | `ai-master` has none; all heavy inference is routed to GPU-equipped peers |
| **NVMe** | Non-Volatile Memory Express | High-speed SSD interface on `ai-master`'s 238.5 GB boot drive |
| **GbE** | Gigabit Ethernet | The 1000 Mb/s network link (`eno1`) carrying all cluster traffic |
| **API** | Application

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 03:56 PM EST.*
