# Node Deep-Dive: ai-master

## Overview

`ai-master` is the homelab's **control plane and Ansible orchestrator**. It is a compact Lenovo ThinkCentre that runs no GPU workloads itself; instead, it coordinates configuration management across every other node and hosts the Raphael web interface that serves as the lab's operational dashboard.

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

- **ansible** — the orchestration engine itself, enabling this node to push playbooks to every other homelab host.

### Phase 2 — Raphael Runner

The `raphael-web.service` systemd unit is deployed to `/etc/systemd/system/`, configured to start on boot and bind to port `8090`. This serves the Raphael dashboard UI.

---

## How It Wires Together

### Data Flow

1. **Operator → ai-master:** The operator SSHes into `ai-master` or accesses the Raphael web UI at `http://192.168.1.102:8090`.
2. **ai-master → All Nodes:** From here, Ansible playbooks in `~/homelab-iac/playbooks/` are executed against the full inventory defined in `~/homelab-iac/inventory.json`. Each node (e.g., `agx-orin`, `maynard-Z170N-Gaming-5`, `orin-nano`) receives its own playbook targeting its hardware profile.
3. **State Tracking:** The `profile_infra.yaml` file records defined vs. detected state for every node. `ai-master` itself shows **zero drift**—its defined roles and services match what is observed at runtime.

### Network Topology

| Node | IP | Role |
|------|----|------|
| `ai-master` | `192.168.1.102` | Control plane |
| `agx-orin` | (inventory) | Tier-2 deep strategist |
| `maynard-Z170N-Gaming-5` | (inventory) | Tier-1 fast tactician |
| `orin-nano` | (inventory) | Edge worker |

All nodes communicate over the `192.168.1.0/24` LAN. `ai-master` initiates SSH connections outbound; no inbound ports are opened beyond `8090` for the Raphael UI.

### Service Lifecycle

Per the **Service Bringup SOP** (`runbooks/service-bringup-sop.md`):

1. Prepare the service directory on the target node.
2. Deploy via the relevant Ansible playbook.
3. Start and enable the systemd unit.
4. Verify with health checks and log review.
5. Commit changes to `homelab-iac` and update the wiki.

---

## Recent Changes

Recent commits have focused on the **orchestrator and Raphael UI** rather than `ai-master` hardware changes:

- **Dynamic LLM nodes & mode-aware Auto routing** — expanded the routing logic to handle multiple inference backends.
- **4-zone KV cache architecture** — added thread lifecycle management and context-aware tool gating in the orchestrator.
- **Tool parse/lint error cap** — harness now retries consecutive tool errors at most 2 times before failing.
- **Wiki guard improvements** — centralized path/markdown linting and enforced a max 4-column mobile table rule.

These changes reflect active development on the control plane software stack that `ai-master` hosts and executes.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 08:40 PM EST.*
