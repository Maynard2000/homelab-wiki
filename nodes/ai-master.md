# Node Deep-Dive: ai-master

## Overview

`ai-master` is the homelab's **control plane and Ansible orchestrator**. It is a compact Lenovo ThinkCentre that runs no GPU workloads and hosts no inference models. Instead, it coordinates configuration management across every other node and serves the Raphael web interface—the lab's operational dashboard.

---

## Hardware Profile

| Component | Detail |
|-----------|--------|
| Node | `ai-master` (`192.168.1.102`) |
| Model | Lenovo ThinkCentre 10T8S2BC00, x86_64 |
| CPU | Intel Core i5-8500T @ 2.10 GHz (6 cores, 6 threads) |
| RAM | 16 GB DDR4-2666 (1 of 2 slots populated; 32 GB max) |
| Storage | 238.5 GB Lenovo NVMe SSD (`nvme0n1`) |
| GPU | Intel UHD Graphics 630 (integrated, no discrete GPU) |
| Network | Intel I219-V Gigabit Ethernet (`eno1`, 1000 Mb/s) |
| BIOS | LENOVO M1UKT28A (2019-02-18) |

**Key takeaway:** This is a low-power, fanless-class box with no CUDA capability. It is deliberately kept off the inference path and used exclusively for orchestration and control tasks.

---

## Roles

| Role | Status |
|------|--------|
| `control-plane` | Defined & Detected |
| `ansible-orchestrator` | Defined & Detected |

No future roles are planned. The node's job is singular: manage the rest of the lab.

---

## Services

### raphael-web

| Property | Value |
|----------|-------|
| Port | `8090` |
| Systemd Unit | `raphael-web.service` |
| State | Enabled & Running |

This is the **Raphael web interface**—the primary UI for interacting with the homelab. It is a user-space service running under the `maynard` account.

---

## Deployment: What Gets Installed

The Ansible playbook `playbooks/ai-master.yml` provisions the node in two phases:

### Phase 1 — Control-Plane Packages

Installed via `apt`:

- **ansible** — the orchestration engine itself, used to push configuration to every other node in the lab.
- **git** — version-control client for pulling and pushing the `homelab-iac` repository.
- **python3 / pip** — runtime and package manager required by Ansible modules and Raphael tooling.

### Phase 2 — Raphael Web Service

- The `raphael-web.service` systemd unit is installed and enabled, binding to port **8090**.
- The service runs the Raphael dashboard, which provides the operator with a browser-based interface for lab status, tool invocation, and RAG search.

---

## How It Is Wired Together

### Ansible Orchestrator

`ai-master` hosts the `~/homelab-iac` repository—the single source of truth for all infrastructure configuration. From here, Ansible playbooks target every registered node:

- **`orin-nano`** — Sensory & RAG Hub (router, STT/TTS, Qdrant, OtterWiki, NFS)
- **`maynard-Z170N-Gaming-5`** — Tier-1 Fast Tactician (bare-metal GPU inference via `llama-server`)
- **`agx-orin`** — Tier-2 Deep Strategist (high-context reasoning, Qdrant/RAG mirror)

Each node's intent is declared in `profile_infra.yaml` and resolved dynamically from `inventory.json`. The `ai-master` node reads these files, detects drift between defined and observed state, and pushes corrections.

### Data Flow

1. **Operator → Raphael Web (port 8090):** The operator interacts with the lab through the browser UI.
2. **Raphael → Ansible:** Configuration changes are codified in `homelab-iac` and applied via playbooks.
3. **Ansible → All Nodes:** SSH-based provisioning ensures every node matches its declared state.
4. **RAG Sync:** Recent commits show `sync_rag` now includes OtterWiki and sends deleted document paths during incremental syncs to Qdrant, keeping vector stores consistent across `orin-nano` and `agx-orin`.

### Recent Hardening

Recent commits reveal active development on the control plane:

- **4-Phase State Machine:** The harness was refactored into `PLAN → VALIDATE → EXECUTE → UPDATE_STATE`, providing structured tool execution with safety gates.
- **2-Stage Stall Abort:** The watchdog now detects and aborts stalled operations in two stages, with ticket deduplication and max-sequence IDs.
- **Secret Redaction:** Sensitive data is automatically redacted from logs and tickets.
- **Tool Safety Invariant:** The prompt system is synced with `harness_policy.MUTATING_TOOLS` to prevent unauthorized state changes.

---

## Drift Status

| Defined | Detected | Drift |
|---------|----------|-------|
| active | active | **none** |

The node is fully aligned with its declared intent. No loaded models (as expected—this node runs no inference).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **IaC** | Infrastructure as Code | The entire lab is managed declaratively via `profile_infra.yaml` and Ansible playbooks. `ai-master` is the IaC execution point. |
| **RAG** | Retrieval-Augmented Generation | `ai-master` triggers `sync_rag` to keep vector databases current across the lab, ensuring inference nodes have fresh knowledge. |
| **NVMe** | Non-Volatile Memory Express | The SSD protocol on this node—faster than SATA, critical for Ansible playbook execution speed. |
| **SSH** | Secure Shell | The transport Ansible uses to reach every other node from `ai-master`. |
| **GPU** | Graphics Processing Unit | This node has none (only integrated Intel UHD 630), which is why it's excluded from inference workloads. |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform—absent here, confirming no inference role. |
| **RAM** | Random Access Memory | 16 GB is sufficient for orchestration but would be insufficient for loading large language models. |
| **MT/s** | Mega Transfers per second | DDR4-2666 means 2666 million transfers/second—adequate for control-plane work. |
| **NUMA** | Non-Uniform Memory Access | Single-socket topology here; no NUMA complexity to manage. |
| **STT/TTS** | Speech-to-Text / Text-to-Speech | Services running on `orin-nano`, orchestrated from `ai-master`. |
| **NFS** | Network File System | Shared storage served by `orin-nano`, configured via `ai-master` playbooks. |
| **Drift** | Configuration Drift | The gap between declared intent (`defined`) and observed reality (`detected`). This node shows zero drift. |
| **Systemd** | System Daemon | Linux init system; `raphael-web.service` is managed as a systemd unit for automatic restart and boot-time startup. |
| **MoE** | Mixture of Experts | Model architecture used on `agx-orin` (Qwen4-35B-A3B)—not loaded here, but relevant to understanding why inference is offloaded. |
| **OOM** | Out of Memory | A risk on memory-constrained nodes; `ai-master`'s 16 GB is safe for orchestration but would OOM on large model loads. |
| **TTL** | Time to Live | Relevant to RAG cache entries and DNS; ensures stale data expires in the sync pipeline. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 07:53 AM EST.*
