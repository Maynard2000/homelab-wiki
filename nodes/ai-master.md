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
- **git** — version-control client for pulling and syncing the `homelab-iac` repository.
- **python3 / pip** — runtime dependencies for Ansible modules and any Python-based tooling.

### Phase 2 — Service Configuration

- **raphael-web.service** — a systemd unit that launches the Raphael web UI on port `8090`. This is the only persistent service declared for this node.

---

## How It Wires Together

### Ansible Orchestration

`ai-master` hosts the `homelab-iac` repository at `~/homelab-iac`. This repo contains:

- **`inventory.json`** — live addresses, SSH ports, and hardware specs for every node.
- **`profile_infra.yaml`** — the canonical infrastructure profile defining roles, services, and drift status for each node.
- **Playbooks** — per-node YAML playbooks (e.g., `playbooks/ai-master.yml`) that define what gets installed and configured.

When a configuration change is needed, the operator (or Raphael itself) runs an Ansible playbook from `ai-master`, which SSHes into target nodes and applies the desired state.

### Raphael Control Plane

The `raphael-web` service on port `8090` serves as the operational dashboard. It handles:

- **PI (Personal Intelligence) routing** — directing user requests to the appropriate inference tier.
- **Tool registries** — managing which tools are available and their safety invariants.
- **State management** — tracking lab status, drift, and service health.

Recent commits show active development on the harness state machine (a 4-phase pipeline: `PLAN → VALIDATE → EXECUTE → UPDATE_STATE`), watchdog hardening with 2-stage stall abort, and RAG sync improvements including incremental document deletion and OtterWiki integration.

### Data Flow

```
User → raphael-web (:8090)
         ↓
   Harness State Machine (PLAN→VALIDATE→EXECUTE→UPDATE_STATE)
         ↓
   Tool Registry / PI Router
         ↓
   Ansible playbooks → SSH → target nodes
```

`ai-master` never runs model weights or vector databases. It routes requests outward to:

- **`orin-nano`** — for RAG search, STT/TTS, and fast triage routing.
- **`maynard-Z170N-Gaming-5`** — for Tier-1 fast inference (code & ops tasks).
- **`agx-orin`** — for Tier-2 deep reasoning and high-context tasks.

---

## Drift Status

Per `profile_infra.yaml`, `ai-master` shows **zero drift**: defined state matches detected state perfectly. No models are loaded (`loaded_models: []`), confirming this node stays purely in the control plane.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **NVMe** | Non-Volatile Memory Express | The fast SSD protocol on `ai-master`'s storage—ensures quick playbook execution and git operations. |
| **SSH** | Secure Shell | The protocol Ansible uses to remotely configure every other node from `ai-master`. |
| **PI** | Personal Intelligence | The routing layer that decides which inference tier handles a user request. |
| **RAG** | Retrieval-Augmented Generation | A technique where relevant documents are fetched before generating a response; `ai-master` triggers RAG syncs but doesn't host the vector DB itself. |
| **STT** | Speech-to-Text | Converting audio to text; hosted on `orin-nano`, not on `ai-master`. |
| **TTS** | Text-to-Speech | Converting text to audio; also on `orin-nano`. |
| **IaC** | Infrastructure as Code | The practice of defining server configuration in version-controlled files (like `profile_infra.yaml`) rather than manual setup. |
| **Drift** | Configuration Drift | When a node's actual state diverges from its declared intent; `ai-master` has zero drift. |
| **Systemd Unit** | — | A service definition file managed by systemd (Linux's init system); `raphael-web.service` keeps the web UI alive. |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform; absent on `ai-master`, which is why it runs no inference. |
| **NUMA** | Non-Uniform Memory Access | A memory architecture detail; `ai-master` has a single NUMA node, meaning all cores access memory uniformly. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 06:41 AM EST.*
