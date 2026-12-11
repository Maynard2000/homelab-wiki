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

---

## What Is Installed & Configured

### 1. Raphael Web Runner (`raphael-web`)

The core service on this node. It is a **FastAPI-based AI agent interface** that acts as the stateless control plane for the entire homelab. Key characteristics:

- **Stateless design**: The node does not persist conversation state locally. Thread state is offloaded to other nodes via the `offload-thread-state.yml` Ansible playbook, which uses `ansible.builtin.lineinfile` to push state references.
- **4-Phase State Machine**: Recent refactoring (`3b90bcc`) extracted a clean state machine with four phases: **PLAN → VALIDATE → EXECUTE → UPDATE_STATE**. Every incoming request flows through these phases in order, ensuring that tool calls are validated before execution.
- **Tool Safety Invariant**: A recent commit (`f29edaa`) synced the `TOOL SAFETY INVARIANT` prompt with `harness_policy.MUTATING_TOOLS`, ensuring the AI agent's system prompt is always aligned with the actual set of tools that can mutate state. This prevents the agent from accidentally invoking destructive operations outside its policy boundary.
- **Watchdog & Ticket System**: A 2-stage stall abort mechanism (`dac8ccd`) monitors for hung agent loops. If a tool call stalls, the watchdog first attempts a soft abort, then escalates to a hard kill. Ticket deduplication and max-sequence IDs prevent duplicate alerts, and secret redaction ensures sensitive data never leaks into ticket bodies.

### 2. Ansible Controller (`~/homelab-iac`)

The AI Master Node is the **IaC (Infrastructure as Code) controller** for the entire cluster. The `~/homelab-iac` repository contains:

- **Playbooks**: YAML-based automation scripts for deploying and configuring services across all nodes (e.g., `offload-thread-state.yml`, service bringup playbooks).
- **Inventory**: `inventory.json` and `profile_infra.yaml` define every node's address, role, and hardware profile. These resolve dynamically — no hardcoded IPs in playbooks.
- **Runbooks**: Step-by-step SOPs like `service-bringup-sop.md` that codify the deployment process: select node → prepare directory (`/opt/<service>`) → deploy via Ansible → start via systemd/OpenRC → verify health → commit to Git → update wiki.

### 3. RAG Sync Integration

Recent commits show the AI Master Node participating in **RAG (Retrieval-Augmented Generation)** synchronization:

- **`sync_rag`**: Incremental sync that sends deleted document paths to keep the vector store clean (`dfe0085`).
- **OtterWiki inclusion**: The wiki content is now included in `sync_rag` and synced to Qdrant on every commit (`aafa184`), ensuring the AI agent always has access to the latest documentation.
- **Inline search optimization**: When verified lessons match, `rag_search` runs inline rather than as a separate step (`c3af6f0`), reducing latency.

---

## How It Is Wired Together

### Data Flow

1. **User request** arrives at `raphael-web` (FastAPI endpoint on `ai-master`).
2. **PLAN phase**: The agent determines which tools or nodes are needed.
3. **VALIDATE phase**: The tool safety invariant checks whether the requested tool is in `MUTATING_TOOLS` and whether the action is permitted.
4. **EXECUTE phase**: The agent dispatches work — inference requests go to `maynard-Z170N-Gaming-5` or `agx-orin` via `llama-server`; RAG queries hit `orin-nano`'s Qdrant instance; infrastructure changes run through Ansible playbooks from `~/homelab-iac`.
5. **UPDATE_STATE phase**: Thread state is offloaded (not persisted locally), and any wiki or RAG changes are committed and synced.

### Deployment Pipeline

All services on `ai-master` follow the standard bringup SOP:

- Services are deployed via **Ansible playbooks** from the `homelab-iac` repo.
- Each service gets its own directory under `/opt/<service>`.
- Services are managed by **systemd** (user-level units for Raphael components).
- Post-deployment: health checks, log review, Git commit, and wiki update.

### Network

The node communicates over `eno1` at 1 Gb/s (Intel I219-V, MAC `e8:6a:64:e8:3f:5b`). As the control plane, it initiates connections outward to GPU nodes for inference and to `orin-nano` for RAG/vector operations. It does not serve as an inference endpoint itself.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **IaC** | Infrastructure as Code | The entire cluster is managed via Ansible playbooks in `~/homelab-iac`. No manual SSH configuration — everything is declarative and version-controlled. |
| **RAG** | Retrieval

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 09:37 AM EST.*
