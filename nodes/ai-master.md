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

- **ansible** — the orchestration engine itself
- **git** — version control for the `homelab-iac` repository

### Phase 2 — Raphael Runner

The `raphael-web.service` systemd unit is deployed to `/etc/systemd/system/`, configured to start on boot and bind to port `8090`.

---

## How It Wires Together

### Orchestration Flow

1. `ai-master` holds the `homelab-iac` repository at `~/homelab-iac`.
2. The Ansible inventory (`~/homelab-iac/inventory.json`) maps every node's IP, SSH port, and FQDN.
3. Playbooks (e.g., `playbooks/z170n.yml`, `playbooks/ai-master.yml`) are executed from this node to configure remote targets.
4. Each playbook deploys services, writes systemd units, and notifies handlers to restart changed services.

### Data Flow

- **Outbound:** SSH connections to all registered nodes for configuration pushes.
- **Inbound:** HTTP requests on port `8090` to the Raphael web UI.
- **No inference traffic** passes through this node—it is purely a control-plane coordinator.

### Recent Changes (from Git)

Recent commits show active development on the orchestrator's tool-use architecture:

- **4-zone KV cache architecture** with thread lifecycle and context-aware `create_tool` gate
- **Harness error cap** at 2 retries for consecutive tool parse/lint errors
- **Wiki guard** enforcing max 4-column mobile tables and centralized path/markdown linting
- **Defensive tool JSON/Markdown parsing** with error recovery

These changes refine how the orchestrator manages multi-node deployments and maintains wiki documentation integrity.

---

## Drift Status

| Field | Value |
|-------|-------|
| Defined | active |
| Detected | active |
| Drift | none |

The node's declared state matches its observed reality. No configuration drift detected.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 04:35 AM EST.*
