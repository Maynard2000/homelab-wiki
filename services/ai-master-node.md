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

The primary application on this node. It is a **FastAPI-based AI agent interface** that acts as the conversational and operational front-end for the homelab. Key characteristics:

- **Stateless design** — the node can be rebuilt from scratch via Ansible without data loss.
- **4-Phase State Machine** — recent refactoring extracted a clean `PLAN → VALIDATE → EXECUTE → UPDATE_STATE` harness, ensuring every agent action passes through a safety gate before execution.
- **Tool Safety Invariant** — the harness policy (`harness_policy.MUTATING_TOOLS`) is synced with the prompt layer so the agent never mutates infrastructure without explicit validation.
- **Watchdog & Ticket System** — a 2-stage stall abort mechanism, ticket deduplication, max-sequence IDs, and secret redaction prevent runaway processes and credential leaks.

### 2. Ansible Controller (`~/homelab-iac`)

The `homelab-iac` repository lives here and drives all cluster deployments:

- **Playbooks** — YAML-based automation for every service (e.g., `offload-thread-state.yml`, service bringup playbooks).
- **Inventory** — `inventory.json` and `profile_infra.yaml` resolve node addresses and specs dynamically.
- **Runbooks** — documented SOPs in `docs/runbooks/` (e.g., `service-bringup-sop.md`) for repeatable deployments.

### 3. RAG Sync Pipeline

Recent commits show the AI Master Node participates in **incremental RAG synchronization**:

- `sync_rag` now sends deleted document paths during incremental syncs (not just additions).
- **OtterWiki** is included in `sync_rag`, and Qdrant is synced on every commit.
- When verified lessons match, `rag_search` runs inline for faster response.

---

## How It Is Wired Together

### Deployment Flow

1. **Source of truth** — All infrastructure definitions live in `~/homelab-iac` on `ai-master`.
2. **Ansible playbooks** — Target nodes are defined in `inventory.json`; playbooks push configurations via SSH.
3. **Service bringup SOP** — New services follow a standard path: select node → prepare directory (`/opt/<service>`) → deploy via playbook → start via systemd/OpenRC → verify health → commit to Git → update wiki.
4. **Thread state offloading** — The `offload-thread-state.yml` playbook manages state synchronization back to `ai-master`, keeping the control plane aware of worker progress.

### Data Flow

```
User → raphael-web (ai-master)
         │
         ├─ PLAN/VALIDATE (local state machine)
         ├─ EXECUTE → routes inference to maynard-Z170N-Gaming-5 or agx-orin
         ├─ RAG lookup → orin-nano (Qdrant + raphael-rag)
         └─ UPDATE_STATE → writes back, syncs via sync_rag
```

- **Inference** is offloaded to GPU nodes (`maynard-Z170N-Gaming-5`, `agx-orin`) via `llama-server`.
- **RAG/vector search** hits `orin-nano`'s Qdrant instance.
- **STT/TTS** (speech-to-text / text-to-speech) is handled by `raphael-stt` and `raphael-tts` on `orin-nano`.

### Network

| Interface | Speed | MAC |
|-----------|-------|-----|
| `eno1` (Intel I219-V) | 1000 Mb/s | `e8:6a:64:e8:3f:5b` |

The node communicates with the cluster over the `192.168.1.0/24` LAN. No special VLANs or tunnels are configured — standard GbE switching.

---

## Key Design Decisions

- **CPU-only by design** — The i5-8500T handles orchestration, API serving, and light tasks. Heavy LLM inference is never run locally.
- **Stateless control plane** — If `ai-master` dies, it can be reprovisioned from `homelab-iac` in minutes. No critical state lives only here.
- **Safety-first harness** — The 4-phase state machine and tool safety invariant ensure the AI agent cannot accidentally mutate infrastructure without passing validation gates.
- **Incremental RAG sync** — By syncing deletions and OtterWiki content on every commit, the knowledge base stays current without full re-indexing.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **IaC** | Infrastructure as Code | The entire cluster is defined in `~/homelab-iac` as declarative YAML/JSON — no click-ops. |
| **RAG** | Retrieval-Augmented Generation | The agent retrieves relevant documents from Qdrant before answering, grounding responses in homelab knowledge. |
| **API** | Application Programming Interface | `raphael-web` exposes a FastAPI interface for agent interactions. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 12:09 PM EST.*
