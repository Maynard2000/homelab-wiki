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
- **git** — version-control client for pulling IaC repos and tracking changes.

### Phase 2 — Service Configuration

- **raphael-web.service** — a systemd unit that launches the Raphael web UI on port `8090`. The unit is set to `enabled` so it starts on boot.

---

## How It Is Wired Together

### Network Identity

`ai-master` is reachable at `192.168.1.102` over SSH. Its inventory entry in `homelab-iac/inventory.ini` (and mirrored in `inventory.json`) defines the address, SSH port, and FQDN used by every playbook that targets it.

### Data Flow

1. **Operator → ai-master:** The operator SSHes into `ai-master` and runs Ansible playbooks from `~/homelab-iac`.
2. **ai-master → other nodes:** Ansible uses the inventory file to SSH into `agx-orin`, `maynard-Z170N-Gaming-5`, `orin-nano`, `pi4-worker-01`, and other registered nodes, pushing configuration and restarting services as needed.
3. **Operator → Raphael UI:** The operator (or Raphael itself) hits `http://192.168.1.102:8090` to access the web dashboard.

### Drift Status

Per `profile_infra.yaml`, `ai-master` has **zero drift**—defined state matches detected state exactly. No models are loaded (`loaded_models: []`), consistent with its role as a pure orchestration node.

---

## Recent Changes (Git Log)

Recent commits touching the homelab-iac repo include:

- **reset_sandbox tool** added to mutating-tools confirmation gate, with verified immutable overlayroot reset and boot-timestamp validation via `inventory.ini`.
- **create_tool hardening** — fence/think stripping and syntax retry logic improved.
- **worker-01 rename** — `pi4-worker-01` renamed to `worker-01` in telemetry metadata, triage, and inventory.
- **180s hang-watchdog** wired into task heartbeats and the ticket engine.

These changes affect the orchestration layer that `ai-master` drives, but the node's own service footprint (single `raphael-web` service on port 8090) remains unchanged.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 04:45 PM EST.*
