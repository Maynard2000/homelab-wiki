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

### Phase 2 — Raphael Web Service

- The `raphael-web.service` systemd unit is installed and enabled, binding to port **8090**
- The service runs the Raphael dashboard, which provides the operational UI for the lab

---

## How It Is Wired Together

### Ansible Orchestration

`ai-master` hosts the `homelab-iac` repository at `~/homelab-iac`. This repo contains:

- **`inventory.json`** — live addresses and specs for every node, resolved dynamically
- **`profile_infra.yaml`** — the canonical infrastructure profile defining roles, services, and drift semantics
- **Playbooks** — per-node provisioning recipes (e.g., `playbooks/ai-master.yml`)

When a playbook run is triggered, Ansible SSHes into each target node using credentials and addresses from `inventory.json`. The `profile_infra.yaml` file acts as the **source of truth** for what each node *should* look like (defined state) versus what it *actually* looks like (detected state). Drift is calculated by comparing these two.

### Raphael Control Plane

The Raphael system on `ai-master` handles:

- **PI (Prompt Intelligence) routing** — directing user requests to the appropriate inference tier
- **Tool registries** — managing which tools the AI agent can invoke
- **State management** — tracking conversation context and task state

It explicitly does **not** host heavy model weights or vector databases. Those live on `orin-nano`, `maynard-Z170N-Gaming-5`, and `agx-orin`.

### Data Flow

```
User → raphael-web (:8090) → PI routing logic
                              ├→ maynard-Z170N-Gaming-5 (:8080) — fast tasks
                              ├→ agx-orin (:8080) — deep reasoning
                              └→ orin-nano (:8002) — RAG retrieval
```

`ai-master` never runs inference locally. It routes requests outward and manages the lab's configuration state.

### Recent Changes (from Git)

Recent commits show active hardening of the control plane:

- **Tool safety invariant** synced with `harness_policy.MUTATING_TOOLS` — ensures the agent cannot invoke destructive tools without validation
- **4-phase state machine** (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`) — refactored harness for safer tool execution
- **RAG sync improvements** — `sync_rag` now sends deleted document paths during incremental syncs and includes OtterWiki
- **Watchdog hardening** — 2-stage stall abort, ticket dedup, max-seq IDs, and secret redaction

---

## Drift Status

Per `profile_infra.yaml`:

| Field | Value |
|-------|-------|
| Defined | active |
| Detected | active |
| Drift | **none** |
| Loaded Models | *(empty — no inference on this node)* |

The node is fully in sync with its declared intent. No configuration drift detected.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **IaC** | Infrastructure as Code | The entire homelab is provisioned via Ansible playbooks and YAML profiles—no manual SSH config |
| **PI** | Prompt Intelligence | The routing layer on `ai-master` that decides which inference node handles a request |
| **RAG** | Retrieval-Augmented Generation | `ai-master` triggers RAG syncs but doesn't host the vector DB itself (that's `orin-nano`/`agx-orin`) |
| **NVMe** | Non-Volatile Memory Express | The fast SSD interface on this node's storage—enables quick playbook runs |
| **SSH** | Secure Shell | The protocol Ansible uses to reach every other node from `ai-master` |
| **YAML** | YAML Ain't Markup Language | The format for `profile_infra.yaml` and all Ansible playbooks |
| **UI** | User Interface | `raphael-web` on port 8090 is the lab's primary UI |
| **Drift** | Configuration Drift | The delta between *defined* intent and *detected* reality—monitored per node |
| **GPU** | Graphics Processing Unit | Absent on this node (only integrated Intel UHD 630), which is why it's excluded from inference |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU compute platform—unavailable here, confirming no inference role |
| **MT/s** | Mega Transfers per second | RAM speed metric (2666 MT/s for this node's DDR4) |
| **NUMA** | Non-Uniform Memory Access | Memory architecture—this node has a single NUMA node (node0), typical for desktop-class hardware |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 07:15 PM EST.*
