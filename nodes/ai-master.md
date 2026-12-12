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

- **ansible** — the orchestration engine itself, used to push configuration to all other nodes.
- **git** — version-control client for pulling/pushing the `homelab-iac` repository.

### Phase 2 — Raphael Web Service

- The `raphael-web.service` systemd unit is installed and enabled, binding to port **8090**.
- This service serves the Raphael dashboard and acts as the user-facing entry point for the entire lab.

---

## How It Is Wired Together

### Ansible Orchestrator

`ai-master` hosts the `homelab-iac` repository at `~/homelab-iac`. This repo contains:

- **`inventory.json`** — live addresses and specs for every node, resolved dynamically.
- **`profile_infra.yaml`** — the canonical infrastructure profile defining roles, services, and drift status for all nodes.
- **Playbooks** — per-node YAML playbooks (e.g., `playbooks/ai-master.yml`) that define what gets installed and configured.

When a configuration change is needed, the operator runs an Ansible playbook from `ai-master`, which SSHes into target nodes and applies the desired state.

### Network Position

`ai-master` sits on the `192.168.1.0/24` LAN at `192.168.1.102`. It communicates with:

- **`orin-nano`** — for RAG sync, OtterWiki ingestion, and Qdrant vector database operations.
- **`maynard-Z170N-Gaming-5`** — Tier-1 inference node for fast code/ops tasks.
- **`agx-orin`** — Tier-2 deep reasoning node with high-context models.

### Recent Activity

Recent commits show active development on the control plane:

- **Harness refactoring** — a 4-phase state machine (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`) was extracted for cleaner tool execution.
- **RAG sync improvements** — `sync_rag` now includes OtterWiki and sends deleted document paths during incremental syncs.
- **Watchdog hardening** — 2-stage stall abort, ticket deduplication, max-seq IDs, and secret redaction were added.
- **Tool safety** — `TOOL SAFETY INVARIANT` synced with `harness_policy.MUTATING_TOOLS`.

---

## Drift Status

Per `profile_infra.yaml`, `ai-master` reports **zero drift**:

| Defined | Detected | Future | Drift |
|---------|----------|--------|-------|
| active | active | active | none |

No models are loaded on this node (`loaded_models: []`), confirming its role as a pure orchestration and control node.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **NVMe** | Non-Volatile Memory Express | Fast SSD protocol; `ai-master` uses a 238.5 GB NVMe drive for quick I/O during Ansible runs. |
| **RAG** | Retrieval-Augmented Generation | The lab's knowledge pipeline; `ai-master` triggers `sync_rag` to keep vector stores current. |
| **IaC** | Infrastructure as Code | The `homelab-iac` repo is the IaC source of truth; `ai-master` is the machine that executes it. |
| **SSH** | Secure Shell | Protocol Ansible uses to remotely configure other nodes from `ai-master`. |
| **YAML** | YAML Ain't Markup Language | Config format for `profile_infra.yaml` and Ansible playbooks. |
| **Drift** | Configuration Drift | Difference between defined intent and detected reality; `ai-master` reports zero drift. |
| **GPU** | Graphics Processing Unit | `ai-master` has none (only integrated Intel UHD 630), keeping it off the inference path. |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU compute platform; absent here, confirming no GPU workloads. |
| **LAN** | Local Area Network | The `192.168.1.0/24` network where all homelab nodes communicate. |
| **Systemd** | System Daemon | Linux init system; `raphael-web.service` is managed as a systemd unit. |
| **APT** | Advanced Package Tool | Debian/Ubuntu package manager used to install ansible and git. |
| **OTTER** | Open Transcription & Transcription Extraction Repository | OtterWiki is the wiki content synced into RAG for knowledge retrieval. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 02:12 PM EST.*
