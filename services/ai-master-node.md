# AI Master Node — Deep Dive

## Overview

The **AI Master Node** (`ai-master`) is the control plane and Raphael runner host in the homelab cluster. It serves as the orchestration brain — running Ansible, hosting the Raphael web runner (a FastAPI-based AI agent interface), and managing user-level systemd services. It is a compact Lenovo ThinkCentre with an Intel i5-8500T, 16 GB RAM, and integrated UHD Graphics 630 (no discrete GPU), making it a CPU-only orchestration node rather than an inference node.

---

## Hardware Profile

| Component | Detail |
|-----------|--------|
| **Node** | `ai-master` (`192.168.1.102`) |
| **Chassis** | Lenovo ThinkCentre (10T8S2BC00, board 312D) |
| **CPU** | Intel Core i5-8500T @ 2.10 GHz (6c/6t, max 3.5 GHz) |
| **RAM** | 16 GB DDR4-2666 (SK Hynix, single DIMM) |
| **Storage** | 238.5 GB Lenovo NVMe 2280S SSD |
| **GPU** | Intel UHD Graphics 630 (integrated) |
| **Network** | Intel I219-V GbE (`eno1`, 1000 Mb/s) |
| **BIOS** | LENOVO M1UKT28A (2019-02-18) |

> **Note:** The second DIMM slot (ChannelB-DIMM0) is empty, leaving a clear upgrade path to 32 GB. There is no discrete GPU, so all AI inference workloads are routed to other nodes (e.g., `maynard-Z170N-Gaming-5` with a GTX 1080 Ti running `llama-server`).

---

## Role in the Cluster

Per `ARCHITECTURE.md`, the homelab assigns each node a role slot. The AI Master Node fills the **Control Plane** slot:

| Role Slot | Hostname | Primary Responsibilities |
|-----------|----------|--------------------------|
| **Control Plane** | `ai-master` (`192.168.1.102`) | Stateless Raphael control plane (`raphael-web`), Ansible controller (`~/homelab-iac`) |
| **Sensory & RAG Hub** | `orin-nano` | Fast triage router, STT/TTS, Qdrant + `raphael-rag`, OtterWiki, NFS |
| **Tier-1 Fast Tactician** | `maynard-Z170N-Gaming-5` | Bare-metal GPU inference (`llama-server`) for fast code & ops tasks |
| **Tier-2 Deep Strategist** | `agx-orin` | High-context deep reasoning (`llama-server`), Qdrant/RAG mirror, vision/ML offload |

Live addresses and specs resolve dynamically from `inventory.json` and `profile_infra.yaml`.

---

## What Is Installed & Configured

### 1. Raphael Web Runner (`raphael-web`)

The core service on this node. It is a **FastAPI-based AI agent interface** that acts as the stateless control plane for the homelab. Key characteristics:

- **Stateless design** — the node does not persist conversation state locally; it delegates inference to GPU nodes and RAG lookups to `orin-nano`.
- **4-Phase State Machine** — recent refactoring (`3b90bcc`) extracted a formal harness state machine: **PLAN → VALIDATE → EXECUTE → UPDATE_STATE**. Every agent interaction flows through these four phases, ensuring tool calls are validated before execution.
- **Tool Safety Invariant** — a policy layer (`harness_policy.MUTATING_TOOLS`) gates which tools can mutate state, synced with the prompt layer (`f29edaa`) to prevent accidental destructive operations.
- **Watchdog & Ticket System** — hardened with 2-stage stall abort, ticket deduplication, max-seq IDs, and secret redaction (`dac8ccd`), ensuring long-running agent sessions don't hang and sensitive data never leaks into logs or tickets.

### 2. Ansible Controller (`~/homelab-iac`)

The AI Master Node is the **Ansible controller** for the entire homelab. All infrastructure-as-code playbooks, inventory files, and role definitions live in `~/homelab-iac`. This includes:

- **Service bringup playbooks** — e.g., `playbooks/offload-thread-state.yml` pushes thread state to `ai-master` via `lineinfile` tasks.
- **RAG sync playbooks** — `sync_rag` now includes OtterWiki and syncs Qdrant on every commit (`aafa184`), with deleted document paths sent during incremental sync (`dfe0085`).
- **Standard Operating Procedures** — documented in `docs/runbooks/service-bringup-sop.md`, covering directory preparation, Ansible deployment, systemd/OpenRC startup, health checks, and rollback procedures.

### 3. User-Level Systemd Services

Raphael services run as **user-level systemd units** rather than system-wide daemons, keeping the node lightweight and avoiding root-level service sprawl.

---

## How It Is Wired Together

### Data Flow Architecture

1. **User → Raphael Web** — A user interacts with Raphael via the FastAPI web interface on `ai-master`.
2. **Raphael → Inference Nodes** — For LLM inference, requests are routed to `maynard-Z170N-Gaming-5` (Tier-1, fast tasks) or `agx-orin` (Tier-2, deep reasoning) running `llama-server`.
3. **Raphael → RAG Hub** — Knowledge retrieval queries hit `orin-nano`, which runs Qdrant (vector database) and `raphael-rag` for semantic search. The `rag_search` function stays inline when verified lessons match (`c3af6f0`), reducing latency.
4. **Ansible → All Nodes** — Configuration management flows outward from `ai-master` to every node in the cluster via SSH and Ansible playbooks.

### Deployment Pipeline

Per the service bringup SOP:

- **Prepare** — Create the service directory on the target node (e.g., `/opt/<service>`).
- **Deploy** — Run the relevant Ansible playbook from `~/homelab-iac/playbooks/`.
- **Start** — Enable and start the service via systemd or OpenRC.
- **Verify** — Health check, log review, and rollback if needed.
- **Commit** — Push changes to the `homelab-iac` repository and update the wiki.

### Thread State Offloading

The playbook `offload-thread-state.yml` demonstrates how state is managed: thread state is pushed to `ai-master` using `ansible.builtin.lineinfile`, keeping the control plane's state synchronized without requiring a dedicated database on this node.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **RAG** | Retrieval-Augmented Generation | Raphael uses RAG to ground responses in homelab documentation via Qdrant on `orin-nano`. |
| **STT** | Speech-to-Text | Runs on `orin-nano` as part of the sensory pipeline; converts voice input to text for Raphael. |
| **TTS** | Text-to-Speech | Runs on `orin-nano`; converts Raphael's responses to audio output. |
| **NFS** | Network File System | `orin-nano` exports NFS shares; `ai-master` can mount them for file access across nodes. |
| **NVMe** | Non-Volatile Memory Express | The SSD protocol on `ai-master`'s 238.5 GB drive — fast random I/O for service logs and state. |
| **GbE** | Gigabit Ethernet | The 1000 Mb/s network

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 01:24 PM EST.*
