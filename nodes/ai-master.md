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

- **ansible** — the orchestration engine itself, enabling this node to push playbooks to every other registered host in the inventory.

### Phase 2 — Raphael Web Service

The `raphael-web.service` systemd unit is deployed and enabled, binding to port **8090**. This serves the Raphael dashboard, which provides the operator with a browser-based interface for monitoring and interacting with the lab.

---

## How It Is Wired Together

### Inventory & Identity

`ai-master` is registered in `~/homelab-iac/inventory.json` and described in `profile_infra.yaml`. Its endpoint details (IP, SSH port, FQDN) are resolved from inventory variables at runtime. The node's hardware facts are captured in `ai-master.yaml` via automated probing (last probed: 2026-12-06).

### Orchestration Flow

1. **Operator triggers** a playbook run from `ai-master` (or via the Raphael UI).
2. **Ansible reads** `~/homelab-iac/inventory.json` to resolve target hosts and their variables.
3. **Playbooks execute** against remote nodes (e.g., `z170n.yml` deploys `llama-server` to `maynard-Z170N-Gaming-5` at port 8080; `agx-orin` runs its own `llama-server` on port 8080).
4. **State is reconciled** against `profile_infra.yaml`, which tracks defined vs. detected vs. future roles and services for drift detection.

### Data Flow Summary

- **Inbound:** HTTP on port 8090 (Raphael web UI) from the operator's browser.
- **Outbound:** SSH to all managed nodes for Ansible task execution.
- **No inference traffic** passes through this node—it is purely a control-plane broker.

### Drift Status

Per `profile_infra.yaml`, `ai-master` reports **zero drift**: defined roles and detected roles are in perfect alignment. The node is active across all lifecycle states (defined, detected, future).

---

## Recent Changes

Recent commits touching the orchestrator and tooling layer include:

- **4-zone KV cache architecture** with thread lifecycle and context-aware `create_tool` gate (orchestrator feature).
- **Tool parse/lint error cap** at 2 consecutive retries in the harness.
- **Wiki guard** enhancements: mobile table linter (max 4 columns), centralized path/markdown linting, and defensive JSON/Markdown parsing with error recovery.

These changes affect the Raphael orchestration layer running on this node, improving reliability of automated tool invocations and wiki generation.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 01:54 PM EST.*
