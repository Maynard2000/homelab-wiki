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
| **Tier-1 Fast Tactician** | `maynard-Z170N-Gaming-5` | Bare-metal GPU inference (`llama-server`) |
| **Tier-2 Deep Strategist** | `agx-orin` | High-context deep reasoning, Qdrant/RAG mirror, vision/ML |

Addresses resolve dynamically from `inventory.json` and `profile_infra.yaml` — never hardcode IPs in playbooks.

---

## What Is Installed & Configured

### 1. Raphael Web Runner (`raphael-web`)

The core service on this node. It is a **FastAPI-based AI agent interface** that implements a **4-phase state machine** for handling user requests:

- **PLAN** — Analyze the request and determine what actions are needed.
- **VALIDATE** — Check proposed actions against safety invariants (e.g., `TOOL SAFETY INVARIANT` synced with `harness_policy.MUTATING_TOOLS`).
- **EXECUTE** — Carry out the validated plan (run commands, query services, etc.).
- **UPDATE_STATE** — Record results, update context, and prepare for the next interaction.

This state machine was recently refactored (commit `3b90bcc`) to cleanly separate planning from execution, improving reliability and auditability.

### 2. Ansible Controller (`~/homelab-iac`)

The `ai-master` node is the **Ansible control node** for the entire homelab. All infrastructure-as-code (IaC) playbooks live in `~/homelab-iac` and are executed from here. Key playbook patterns include:

- **Service bringup** — Following the SOP in `service-bringup-sop.md`: prepare directory → deploy via playbook → start/enable service → verify health → commit to Git.
- **Offload thread state** — Playbooks like `offload-thread-state.yml` push state to `ai-master` using `ansible.builtin.lineinfile` for configuration management.

### 3. RAG Sync Pipeline

Recent commits show active work on the **Retrieval-Augmented Generation** (RAG) knowledge pipeline:

- **`sync_rag`** now includes **OtterWiki** as a knowledge source (commit `aafa184`).
- **Incremental sync** sends deleted document paths to keep the vector store clean (commit `dfe0085`).
- **Qdrant** (vector database) is synced on every commit to ensure fresh embeddings.
- **`rag_search`** is kept inline when verified lessons match, reducing latency (commit `c3af6f0`).

### 4. Watchdog & Ticket System

Hardening was applied to the watchdog and ticket subsystem (commit `dac8ccd`):

- **2-stage stall abort** — Prevents runaway agent loops by escalating abort stages.
- **Ticket dedup** — Avoids duplicate ticket creation.
- **Max-seq IDs** — Ensures monotonic, collision-free ticket identifiers.
- **Secret redaction** — Strips sensitive data from logs and tickets.

---

## How It Is Wired Together

### Data Flow

```
User → raphael-web (FastAPI, ai-master)
         │
         ├─ PLAN/VALIDATE → safety invariants, harness policy
         ├─ EXECUTE → remote inference via llama-server on
         │            maynard-Z170N-Gaming-5 or agx-orin
         ├─ RAG lookup → raphael-rag on orin-nano (Qdrant)
         └─ UPDATE_STATE → persist context, sync OtterWiki
```

### Deployment Model

All services are deployed via **Ansible playbooks** from `~/homelab-iac`. The standard bringup sequence:

1. **Select target node** from inventory (`ai-master`, `orin-nano`, `appliance`, `worker-01`).
2. **Prepare directory** on the target (e.g., `/opt/<service>`).
3. **Deploy** using the relevant playbook (`~/homelab-iac/playbooks/<service>.yml`).
4. **Start & enable** via systemd (or OpenRC on lighter nodes).
5. **Verify** health checks and logs; rollback if needed.
6. **Commit** changes to Git and update the wiki.

### Network & Ports

- `eno1` at 1000 Mb/s provides the primary network path.
- `raphael-web` listens on a FastAPI port (typically 8000) for the agent interface.
- Inference requests are forwarded to `llama-server` endpoints on GPU nodes.
- RAG queries go to Qdrant on `orin-nano`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **IaC** | Infrastructure as Code | The entire homelab is managed via Ansible playbooks in `~/homelab-iac`, making infrastructure reproducible and version-controlled. |
| **RAG** | Retrieval-Augmented Generation | Raphael uses RAG to ground its responses in homelab knowledge (OtterWiki, lessons) via Qdrant vector search. |
| **STT** | Speech-to-Text | Runs on `orin-nano` (`raphael-stt`), converting voice input to text for Raphael. |
| **TTS** | Text-to-Speech | Runs on `orin-nano` (`raph

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 05:10 PM EST.*
