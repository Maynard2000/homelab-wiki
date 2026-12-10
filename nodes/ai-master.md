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
- **git** — required for version-controlled infrastructure-as-code workflows and pulling the `homelab-iac` repository.
- **python3-pip** — Python package manager used to install service dependencies (e.g., Flask, FastAPI) for the Raphael web application.

### Phase 2 — Service Configuration

- **raphael-web.service** — a systemd unit file is deployed to `/etc/systemd/system/`, configured to start on boot (`enabled`) and run the Raphael web application on port `8090`.

---

## How It Is Wired Together

### Network Position

`ai-master` sits at `192.168.1.102` on the lab's Gigabit LAN. It communicates with all other nodes via SSH (standard port 22) to execute Ansible tasks. Its only inbound service is `raphael-web` on port `8090`, which serves the operational dashboard.

### Ansible Orchestration Flow

1. The `homelab-iac` repository (hosted at `~/homelab-iac`) contains `inventory.ini` and all playbooks.
2. `ai-master` runs `ansible-playbook` against the inventory, SSHing into each node to apply configuration.
3. Recent commits show active development of **mutating tools** (e.g., `reset_sandbox`) that are gated through a confirmation step, and a **180-second background hang-watchdog** wired into task heartbeats and the ticket engine.

### Data Flow

```
User Browser → :8090 (raphael-web) → ai-master local app
ai-master → SSH → agx-orin, maynard-Z170N-Gaming-5, orin-nano, worker-01, etc.
```

No inference models are loaded on this node (`loaded_models: []`). All LLM serving is delegated to GPU-equipped nodes (`agx-orin` and `maynard-Z170N-Gaming-5`).

---

## Drift Status

| Defined | Detected | Drift |
|---------|----------|-------|
| active | active | **none** |

The node is fully in sync with its declared intent. No configuration drift has been observed.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 02:01 AM EST.*
