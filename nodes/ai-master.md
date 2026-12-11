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
- **git** — version-control client for pulling/pushing the `homelab-iac` repository
- **python3** and supporting libraries — runtime dependencies for Ansible modules and Raphael tooling

### Phase 2 — Raphael Web Service

The `raphael-web.service` systemd unit is installed and enabled. It binds to port **8090** and serves the Raphael dashboard—a lightweight web application that provides:

- A chat-style interface for querying the lab's AI stack
- Visibility into node health, loaded models, and service status
- A front-end to the Raphael harness (the 4-phase state machine: PLAN → VALIDATE → EXECUTE → UPDATE_STATE)

---

## How It Wires Together

### Ansible Orchestration

`ai-master` holds the canonical IaC repository at `~/homelab-iac`. This repo contains:

- **`inventory.json`** — live addresses and specs for every node
- **`profile_infra.yaml`** — declarative intent (roles, services, drift tracking)
- **`playbooks/`** — per-node provisioning playbooks

When configuration changes are committed, `ai-master` runs the relevant playbook to push changes to target nodes over SSH. It is the **single source of truth** for the lab's desired state.

### RAG Sync Pipeline

Recent commits show `ai-master` participates in the RAG (Retrieval-Augmented Generation) sync pipeline:

- **`sync_rag`** — incremental document sync that sends deleted document paths to keep vector stores consistent
- **OtterWiki inclusion** — the wiki content is synced into the RAG index on every commit
- **Qdrant sync** — vector database updates are triggered on commit to keep embeddings fresh

This means `ai-master` acts as the **git-driven trigger** for knowledge-base updates that flow to `orin-nano` and `agx-orin` (which host Qdrant instances).

### Tool Safety & Harness

The harness policy (`harness_policy.MUTATING_TOOLS`) enforces a **tool safety invariant**—ensuring that destructive operations are gated behind validation. The 4-phase state machine guarantees that no action executes without passing through PLAN and VALIDATE stages first.

### Network Position

```
ai-master (192.168.1.102)
  │
  ├── :8090  → raphael-web (user-facing dashboard)
  ├── SSH    → pushes playbooks to all nodes
  └── git    → triggers RAG sync to orin-nano & agx-orin
```

No model weights, no vector databases, no GPU workloads live here. It is purely **control plane**.

---

## Drift Status

Per `profile_infra.yaml`:

| Defined | Detected | Drift |
|---------|----------|-------|
| active | active | **none** |

The node is in perfect alignment with its declared intent. No configuration drift detected.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **IaC** | Infrastructure as Code | `ai-master` holds the `homelab-iac` repo—declarative configs that define the entire lab's desired state. |
| **RAG** | Retrieval-Augmented Generation | The sync pipeline on `ai-master` keeps vector stores fresh so inference nodes can ground answers in current documents. |
| **SSH** | Secure Shell | The protocol `ai-master` uses to push Ansible playbooks to remote nodes. |
| **NVMe** | Non-Volatile Memory Express | The fast SSD interface on this node's storage—enables quick git operations and playbook execution. |
| **I219-V** | Intel I219-V Ethernet Controller | The Gigabit NIC providing network connectivity for orchestration traffic. |
| **UHD 630** | Intel UHD Graphics 630 | Integrated GPU—confirms no discrete GPU / no CUDA, keeping this node off the inference path. |
| **YAML** | YAML Ain't Markup Language | The format used for `profile_infra.yaml` and node inventory files—human-readable config. |
| **JSON** | JavaScript Object Notation | Format of `inventory.json`—machine-readable node registry. |
| **GPU** | Graphics Processing Unit | Absent on this node by design; inference is offloaded to `maynard` and `agx-orin`. |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU compute platform—unavailable here, confirming no inference capability. |
| **Drift** | Configuration Drift | The delta between defined intent and detected reality; `ai-master` shows zero drift. |
| **Systemd** | Systemd (init system) | Manages `raphael-web.service` lifecycle on this node. |
| **MoE** | Mixture of Experts | Not hosted here, but relevant to the models served by other nodes that `ai-master` orchestrates. |
| **TTL** | Time to Live | Relevant to cache/session management in the Raphael web layer. |
| **OOM** | Out of Memory | A risk mitigated by keeping heavy workloads off this 16 GB node. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 12:24 AM EST.*
