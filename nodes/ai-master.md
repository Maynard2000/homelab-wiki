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

- **ansible** — the orchestration engine itself, used to push configuration to all other nodes
- **git** — version-control client for pulling the `homelab-iac` repository
- **python3** and supporting libraries — runtime for Ansible modules and Raphael tooling

### Phase 2 — Raphael Web Service

The `raphael-web.service` systemd unit is installed and enabled. It binds to port **8090** and serves the Raphael dashboard—a lightweight web application that provides:

- A chat-style interface for querying the lab's AI assistant
- Visibility into node health, loaded models, and service status
- A front-end for triggering RAG searches and viewing tool-execution results

---

## How It Is Wired Together

### Ansible Orchestration

`ai-master` hosts the `homelab-iac` repository at `~/homelab-iac`. This repository contains:

- **`inventory.json`** — live IP addresses, SSH ports, and FQDNs for every node
- **`profile_infra.yaml`** — the canonical infrastructure profile declaring roles, services, hardware specs, and drift status for all nodes
- **Playbooks** — per-node YAML playbooks (e.g., `playbooks/ai-master.yml`) that define what gets installed and configured

When a configuration change is needed, the operator runs an Ansible playbook from `ai-master`. It SSHes into target nodes using credentials and inventory data, applies the desired state, and reports results.

### Raphael Control Loop

Recent commits reveal the Raphael harness architecture running on this node:

- **4-Phase State Machine** (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`) — every AI-driven action goes through a structured pipeline that prevents unvalidated tool calls
- **Tool Safety Invariant** — a policy layer (`harness_policy.MUTATING_TOOLS`) that gates destructive operations behind explicit validation
- **2-Stage Stall Abort & Watchdog** — if a tool execution hangs, the watchdog triggers a staged abort sequence; ticket deduplication and max-sequence IDs prevent duplicate alerts
- **Secret Redaction** — sensitive values are stripped from logs and tool outputs before they reach the user interface

### RAG Sync Pipeline

`ai-master` participates in the RAG (Retrieval-Augmented Generation) sync flow:

- **`sync_rag`** runs on every commit, pushing updated document embeddings to Qdrant (the vector database on `orin-nano` and `agx-orin`)
- **Deleted document paths** are sent during incremental sync to keep the vector store clean
- **OtterWiki** is included in the sync scope, ensuring meeting transcripts and notes are searchable
- When verified lessons match, `rag_search` runs inline to provide immediate context to the response

### Data Flow Summary

1. **Operator → ai-master**: SSH or browser to `raphael-web` on port 8090
2. **ai-master → other nodes**: Ansible SSH pushes using `inventory.json` addresses
3. **ai-master → Qdrant**: `sync_rag` pushes embeddings on commit
4. **ai-master → LLM nodes**: Raphael harness routes inference requests to `maynard-Z170N-Gaming-5` (Tier-1) or `agx-orin` (Tier-2) via their `llama-server` endpoints on port 8080

---

## Drift Status

Per `profile_infra.yaml`, `ai-master` reports **zero drift**:

- Defined state: `active`
- Detected state: `active`
- No loaded models (as expected—no GPU)

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **IaC** | Infrastructure as Code | The entire homelab is managed declaratively via Ansible playbooks and YAML profiles—no manual SSH configuration |
| **RAG** | Retrieval-Augmented Generation | `ai-master` syncs documents to vector DBs so the AI can ground answers in lab-specific knowledge |
| **NVMe** | Non-Volatile Memory Express | The fast SSD protocol on this node's storage—enables quick playbook runs and responsive web serving |
| **SSH** | Secure Shell | The protocol Ansible uses to reach and configure remote nodes |
| **FQDN** | Fully Qualified Domain Name | Each node's complete DNS name used for addressing in inventory |
| **YAML** | YAML Ain't Markup Language | The config format for `profile_infra.yaml` and all Ansible playbooks |
| **API** | Application Programming Interface | `llama-server` and Qdrant expose HTTP APIs that Raphael calls for inference and vector search |
| **GPU** | Graphics Processing Unit | Absent on this node—deliberately excluded from inference to keep it lightweight |
| **RAM** | Random Access Memory | 16 GB is sufficient for orchestration but insufficient for model inference |
| **Drift** | Configuration Drift | The difference between declared intent (`defined`) and observed reality (`detected`)—zero drift means the node matches its spec |
| **State Machine** | 4-Phase Execution Model | PLAN→VALIDATE→EXECUTE→UPDATE_STATE ensures AI actions are safe and reversible |
| **Watchdog** | Stall Detection & Abort | Monitors tool execution and triggers abort if a process hangs, preventing resource exhaustion |
| **Dedup** | Deduplication | Prevents duplicate tickets/alerts from being created when the same issue fires multiple times |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 11:06 PM EST.*
