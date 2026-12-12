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
| **Tier-2 Deep Strategist** | `agx-orin` | High-context deep reasoning, Qdrant/RAG mirror |

---

## What Is Installed & Configured

### 1. Raphael Web Runner (`raphael-web`)

The primary application on this node. It is a **FastAPI-based AI agent interface** that serves as the conversational and orchestration front-end for the entire homelab. Key characteristics:

- **Stateless design** — the node holds no persistent model weights; all inference is offloaded to GPU peers.
- **Agent harness** — recent commits show a **4-phase state machine** (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`) that governs how the agent processes requests. This ensures every action is planned, validated against safety policy, executed, and then state-updated before the next cycle.
- **Tool safety invariant** — a `TOOL SAFETY INVARIANT` is synced with `harness_policy.MUTATING_TOOLS`, meaning the agent knows which tools can mutate state and enforces guardrails before calling them.
- **Watchdog & ticket system** — a 2-stage stall abort mechanism, ticket deduplication, max-sequence IDs, and secret redaction prevent runaway processes and credential leaks.

### 2. Ansible Controller (`~/homelab-iac`)

This node is the **single Ansible control node** for the entire cluster. The `~/homelab-iac` repository contains:

- **Inventory** (`inventory.json`, `profile_infra.yaml`) — dynamic resolution of node addresses and specs.
- **Playbooks** — e.g., `offload-thread-state.yml` pushes thread state back to `ai-master` from worker nodes.
- **Runbooks** — e.g., `service-bringup-sop.md` codifies the standard operating procedure for deploying new services (select node → prepare directory → deploy via Ansible → start via systemd/OpenRC → verify → commit to Git → update wiki).

### 3. RAG Sync Pipeline

Recent commits reveal an active **RAG (Retrieval-Augmented Generation) knowledge sync** pipeline:

- `sync_rag` now includes **OtterWiki** as a knowledge source and syncs to **Qdrant** (vector database) on every commit.
- Deleted document paths are sent during incremental sync to keep the vector store clean.
- `rag_search` runs inline when verified lessons match, ensuring fast retrieval without unnecessary round-trips.

---

## How It Is Wired Together

### Data Flow

1. **User → `raphael-web`** — The user interacts via the FastAPI web interface on `ai-master`.
2. **`raphael-web` → Triage Router** — Requests are routed through `raphael-router` on `orin-nano`, which classifies the request type.
3. **RAG Retrieval** — The agent queries Qdrant (hosted on `orin-nano`) for relevant context. Knowledge sources include OtterWiki and curated lessons synced via `sync_rag`.
4. **Inference Offload** — Heavy LLM inference is sent to `maynard-Z170N-Gaming-5` (Tier-1) or `agx-orin` (Tier-2) via `llama-server`.
5. **State Update** — Results flow back to `ai-master`, where the 4-phase state machine updates conversation and task state.
6. **Ansible Deployments** — Configuration changes are codified in `~/homelab-iac` and deployed via Ansible playbooks to any node in the cluster.

### Deployment Model

- **Git-driven IaC** — All infrastructure state lives in `~/homelab-iac`. Changes are committed to Git, then applied via Ansible.
- **Service bring-up SOP** — New services follow a standardized runbook: create directory on target node, deploy via Ansible playbook, enable via systemd, verify health, commit, and update documentation.
- **Thread state offload** — Worker nodes push their thread state back to `ai-master` via dedicated Ansible playbooks (`offload-thread-state.yml`), keeping the control plane as the central state registry.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **IaC** | Infrastructure as Code | The entire homelab is managed via Git-versioned Ansible playbooks in `~/homelab-iac`. No manual config — everything is reproducible. |
| **RAG** | Retrieval-Augmented Generation | The agent retrieves relevant documents from Qdrant before generating responses, grounding answers in curated knowledge (OtterWiki, lessons). |
| **API** | Application Programming Interface | `raphael-web` exposes a FastAPI interface for user interaction and inter-service communication. |
| **STT** | Speech-to-Text | Hosted on `orin-nano`; converts voice input to text for the agent pipeline. |
| **TTS** | Text-to-Speech | Hosted on `orin-nano`; converts agent responses back to audio for voice interaction. |
| **NFS** | Network File System | `orin-nano` exports shared storage via NFS, allowing other nodes to access files over the network. |
| **NVMe** | Non-Volatile Memory Express | The SSD protocol on `ai-master`'s 238.5 GB drive — fast block-level access for the OS and application data. |
|

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 08:25 AM EST.*
