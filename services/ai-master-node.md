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

> **Upgrade path:** The second DIMM slot (`ChannelB-DIMM0`) is empty, leaving a clear path to 32 GB. There is no discrete GPU, so all AI inference workloads are routed to other nodes (e.g., `maynard-Z170N-Gaming-5` with a GTX 1080 Ti running `llama-server`).

---

## Role in the Cluster

Per `ARCHITECTURE.md`, the homelab assigns each node a role slot. The AI Master Node fills the **Control Plane** slot:

| Role Slot | Hostname (`IP`) | Primary Responsibilities |
|-----------|------------------|--------------------------|
| **Control Plane** | `ai-master` (`192.168.1.102`) | Raphael control plane (`raphael-web`), Ansible controller |
| **Sensory & RAG Hub** | `orin-nano` | Triage router, STT/TTS, Qdrant + `raphael-rag`, OtterWiki, NFS |
| **Tier-1 Fast Tactician** | `maynard-Z170N-Gaming-5` | Bare-metal GPU inference (`llama-server`) for fast code & ops tasks |
| **Tier-2 Deep Strategist** | `agx-orin` | High-context deep reasoning (`llama-server`), Qdrant/RAG mirror, vision/ML offload |

Live addresses and specs resolve dynamically from `inventory.json` and `profile_infra.yaml`.

---

## What Is Installed & Configured

### 1. Raphael Web Runner (`raphael-web`)

The primary service on this node. It is a **FastAPI-based AI agent interface** that acts as the conversational and operational front-end for the homelab. Key characteristics:

- **Stateless design** — the node is intentionally kept stateless so it can be rebuilt from IaC at any time.
- **4-Phase State Machine** — recent refactoring extracted a `PLAN → VALIDATE → EXECUTE → UPDATE_STATE` harness, giving the agent a structured decision loop rather than a monolithic prompt-response cycle.
- **Tool Safety Invariant** — a policy layer (`harness_policy.MUTATING_TOOLS`) gates which tools the agent can invoke, preventing destructive actions without explicit validation.
- **Watchdog & Ticket System** — a 2-stage stall abort mechanism with ticket deduplication, max-sequence IDs, and secret redaction ensures the agent self-heals from hangs without leaking credentials into logs.

### 2. Ansible Controller (`~/homelab-iac`)

This node is the **single Ansible control node** for the entire cluster. The `~/homelab-iac` repository contains:

- **Playbooks** — e.g., `offload-thread-state.yml` pushes thread state back to `ai-master` from worker nodes.
- **Inventory** — `inventory.json` and `profile_infra.yaml` define every node's hostname, IP, and role.
- **Runbooks** — documented SOPs in `docs/runbooks/` (e.g., `service-bringup-sop.md`) for deploying new services across the cluster.

### 3. RAG Sync Pipeline

Recent commits show the AI Master Node participates in the **RAG (Retrieval-Augmented Generation) sync pipeline**:

- `sync_rag` now sends deleted document paths during incremental syncs, ensuring stale embeddings are pruned.
- **OtterWiki** content is included in `sync_rag`, and **Qdrant** (the vector database) is synced on every commit.
- When verified lessons match, `rag_search` is kept inline rather than offloaded, reducing latency for high-confidence lookups.

---

## How It Is Wired Together

### Deployment Flow

1. **IaC Source of Truth** — All configuration lives in `~/homelab-iac` on `ai-master`. Changes are committed to Git.
2. **Ansible Playbooks** — Playbooks target nodes by hostname from `inventory.json`. The AI Master Node pushes configurations to `orin-nano`, `maynard-Z170N-Gaming-5`, `agx-orin`, and any other registered nodes.
3. **Service Bring-Up SOP** — New services follow a documented process: select node → create directory (`/opt/<service>`) → deploy via Ansible playbook → start via systemd → verify health → commit to Git → update wiki.

### Data Flow

- **Inference requests** from `raphael-web` are routed to GPU nodes (`maynard` for fast tasks, `agx-orin` for deep reasoning). The AI Master Node itself does **not** run inference.
- **RAG queries** hit Qdrant on `orin-nano` (primary) or `agx-orin` (mirror). The sync pipeline on `ai-master` ensures embeddings stay current.
- **Thread state** is offloaded from worker nodes back to `ai-master` via the `offload-thread-state.yml` playbook, keeping the control plane as the state aggregator.

### Network

- Single GbE interface (`eno1`, Intel I219-V) at 1000 Mb/s.
- Static IP: `192.168.1.102`.
- All cluster traffic flows through this node for orchestration, but inference payloads go directly to GPU nodes to avoid bottlenecking the control plane.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **IaC** | Infrastructure as Code | The entire homelab is defined in Git (`~/homelab-iac`), making `ai-master` the rebuildable source of truth. |
| **RAG** | Retrieval-Augmented Generation | The AI agent retrieves relevant documents from a vector DB before answering, grounding responses in real data. |
| **API** | Application Programming Interface | `raphael-web` exposes a FastAPI interface for agent interactions. |
| **STT** | Speech-to-Text | Hosted on `orin-nano`, converts voice input to text for the agent pipeline. |
| **TTS** | Text-to-Speech | Hosted on `orin-nano`, converts agent responses to audio output. |
| **NFS** | Network File System | Shared storage served from `orin-nano`, allowing nodes to access common files. |
| **GPU** | Graphics Processing Unit | `ai-master` has no discrete GPU; inference is

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 09:02 PM EST.*
