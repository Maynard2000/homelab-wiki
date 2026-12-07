# Node Deep-Dive: ai-master

## Overview

`ai-master` is the homelab's **control plane and Ansible orchestrator**. It is a compact Lenovo ThinkCentre that runs no GPU workloads itself; instead, it coordinates configuration management and hosts the Raphael web interface that serves as the lab's operational dashboard.

---

## Hardware Profile

| Component | Detail |
|-----------|--------|
| `ai-master` (`192.168.1.102`) | Lenovo ThinkCentre, x86_64 |
| CPU | Intel Core i5-8500T @ 2.10 GHz (6 cores, 6 threads) |
| RAM | 16 GB DDR4-2666 (1 of 2 slots populated; 32 GB max) |
| Storage | 238.5 GB Lenovo NVMe SSD (nvme0n1) |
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
- **git** — for pulling IaC repo changes
- **jq** — JSON processing for tooling/scripts
- **python3-venv** — isolated Python environments for tool dependencies

### Phase 2 — Directory Structure

Created under `/home/maynard` (owned by `maynard:maynard`, mode `0775`):

- `/home/maynard/lab-runner/` — root of the runner workspace
- `/home/maynard/lab-runner/tools/` — helper scripts and utilities
- `/home/maynard/.config/systemd/user/` — user-level systemd unit files (hosts `raphael-web.service`)

---

## How It Wires Together

```
┌─────────────────────────────────────────────────┐
│  ai-master (192.168.1.102)                      │
│                                                 │
│  ┌───────────────┐     ┌────────────────────┐  │
│  │ raphael-web   │     │ Ansible Orchestrator│  │
│  │ :8090         │     │ (lab-runner/)       │  │
│  └───────┬───────┘     └────────┬───────────┘  │
└──────────┼──────────────────────┼───────────────┘
           │                      │ SSH
           ▼                      ▼
   User Browser          maynard-Z170N-Gaming-5
   (Raphael UI)          agx-orin
                         orin-nano
```

1. **Inbound:** A user hits `http://192.168.1.102:8090` to access the Raphael dashboard.
2. **Outbound (orchestration):** The `lab-runner` directory contains the tooling that executes Ansible playbooks against other nodes (`z170n.yml`, `agx-orin`, `orin-nano`) over SSH.
3. **No inference traffic** flows through this node—it never touches the LLM inference path on port 8080 of the GPU nodes.

---

## Drift Status

| Defined | Detected | Drift |
|---------|----------|-------|
| Active | Active | **None** |

The node is fully in sync with its declared intent. No unplanned services or configuration deviations detected.

---

## Summary

`ai-master` is the brain, not the brawn. It runs a lightweight Ubuntu-based stack with no GPU, no Docker, and no model serving. Its entire purpose is to:

1. Host the **Raphael web UI** on port 8090 for lab interaction.
2. Serve as the **Ansible control node** that pushes configuration to every other machine in the homelab.
3. Maintain the `lab-runner` workspace where orchestration scripts and tools live.

If this node goes down, the inference nodes keep serving—but you lose the ability to manage them and access the Raphael interface.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 06:59 PM EST.*
