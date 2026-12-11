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

| Role Slot | Hostname | Responsibilities |
|-----------|----------|------------------|
| **Control Plane** | `ai-master` (`192.168.1.102`) | Stateless Raphael control plane (`raphael-web`), Ansible controller (`~/homelab-iac`) |
| **Sensory & RAG Hub** | `orin-nano` | Fast triage router, STT/TTS, Qdrant + `raphael-rag`, OtterWiki, NFS |
| **Tier-1 Fast Tactician** | `maynard-Z170N-Gaming-5` | Bare-metal GPU inference (`llama-server`) for fast code & ops tasks |
| **Tier-2 Deep Strategist** | `agx-orin` | High-context deep reasoning (`llama-server`), Qdrant/RAG mirror, vision/ML offload |

---

## What Is Installed & Configured

### 1. Raphael Web Runner (`raphael-web`)

The primary service on this node. It is a **FastAPI-based AI agent interface** that acts as the stateless control plane for the entire homelab. Key characteristics:

- **Stateless design** — the node holds no persistent model weights or vector databases; it orchestrates and delegates.
- **4-Phase State Machine** — recent refactoring (`3b90bcc`) extracted the harness into a clean **PLAN → VALIDATE → EXECUTE → UPDATE_STATE** loop. This means every incoming request flows through planning, safety validation, execution, and state persistence in discrete phases.
- **Tool Safety Invariant** — the harness policy (`harness_policy.MUTATING_TOOLS`) is synced with the prompt layer (`f29edaa`), ensuring the AI agent cannot invoke destructive tools without passing through the VALIDATE phase.
- **2-Stage Stall Abort & Ticket Dedup** — a watchdog system (`dac8ccd`) prevents runaway agent loops by aborting stalled sessions in two stages and deduplicating ticket IDs with max-sequence numbering and secret redaction.

### 2. Ansible Controller (`~/homelab-iac`)

The node hosts the **Infrastructure as Code** repository. All cluster configuration, service deployments, and node provisioning are driven from here via Ansible playbooks. Key playbooks include:

- **`offload-thread-state.yml`** — pushes thread state data to `ai-master` via `lineinfile` module, ensuring the control plane has the latest conversation/context state.
- **Service bringup playbooks** — follow the SOP in `service-bringup-sop.md`: prepare directory → deploy via playbook → start/enable via systemd → verify health → commit to git → update wiki.

### 3. RAG Sync Integration

Recent commits wire `ai-master` into the **Retrieval-Augmented Generation** pipeline:

- **`sync_rag`** now includes **OtterWiki** as a source (`aafa184`), syncing wiki content into the vector store on every commit.
- **Incremental sync** sends deleted document paths (`dfe0085`), ensuring stale embeddings are pruned from Qdrant.
- **Inline `rag_search`** is kept when verified lessons match (`c3af6f0`), reducing unnecessary round-trips to the RAG hub.

---

## How It Is Wired Together

### Data Flow Architecture

1. **User → `raphael-web` (FastAPI)** — requests hit the AI Master Node's web interface.
2. **`raphael-web` → `raphael-router` (`orin-nano`)** — triage routing determines which inference tier handles the request.
3. **Router → `llama-server` (`maynard` or `agx-orin`)** — inference is offloaded to GPU nodes.
4. **RAG lookups → Qdrant (`orin-nano`)** — vector similarity search for context retrieval.
5. **Ansible → all nodes** — configuration management flows outward from `ai-master` via SSH.

### Ports & Services

- **`raphael-web`** — FastAPI application server (port configured in service unit files under `~/homelab-iac`).
- **SSH** — standard port 22 for Ansible controller access to all managed nodes.
- **Systemd units** — services run as user-level systemd units, managed via `systemctl --user`.

### Deployment Pipeline

Per the **Service Bringup SOP**:

1. Select target node from inventory (`ai-master`, `orin`, `appliance`, `worker-01`).
2. Create service directory (e.g., `/opt/<service>`).
3. Deploy via Ansible playbook (`~/homelab-iac/playbooks/<service>.yml`).
4. Start and enable via systemd.
5. Verify health check and logs.
6. Commit changes to `homelab-iac` and update wiki.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **RAG** | Retrieval-Augmented Generation | The homelab syncs wiki and lesson content into Qdrant so the AI agent can retrieve relevant context before answering — `ai-master` triggers syncs but doesn't host the vector DB itself. |
| **IaC** | Infrastructure as Code | All cluster config lives in `~/homelab-iac` as Ansible playbooks and YAML inventories, making the entire homelab reproducible and version-controlled. |
| **STT** | Speech-to-Text | Hosted on `orin-nano` (`raphael-stt`), converts voice input to text for the AI pipeline. |
| **TTS** | Text-to-Speech | Hosted on `orin-nano` (`raphael-tts`), converts AI responses to audio output. |
| **NVMe** | Non-Volatile Memory Express | The SSD protocol on `ai-master`'s 238.5 GB drive — faster than SATA,

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 05:52 AM EST.*
