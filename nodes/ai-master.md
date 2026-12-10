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
- **git** — version control for the `homelab-iac` repository and wiki
- **python3-pip** — Python package manager for tooling dependencies

### Phase 2 — Service Configuration

- Deploys and enables `raphael-web.service` as a systemd unit on port `8090`
- Ensures the service starts on boot and is health-checked

---

## How It's Wired Together

### Data Flow

```
Operator Browser ──:8090──▶ raphael-web (ai-master)
                                │
                                ▼
                    Ansible Playbooks ──SSH──▶ All Nodes
                    (homelab-iac repo)
```

1. **Inbound:** The operator accesses the Raphael dashboard at `http://ai-master:8090` from any device on the LAN.
2. **Outbound:** From this node, Ansible SSHes into every registered node (`agx-orin`, `maynard-Z170N-Gaming-5`, `orin-nano`, `worker-01`, etc.) using the inventory defined in `~/homelab-iac/inventory.ini`.
3. **No model serving:** The `loaded_models` list is empty—this node runs zero inference workloads.

### Recent Operational Changes

Recent commits show active hardening of the control plane:

- **`reset_sandbox` tool** added with a mutating-tools confirmation gate and immutable overlayroot reset capability, verified against the `homelab-iac` inventory
- **Background hang-watchdog** (180s timeout) wired into task heartbeats and the ticket engine
- **`create_tool` fence/think stripping** hardened with syntax retry logic
- **Node rename:** `pi4-worker-01` → `worker-01` propagated through telemetry metadata, triage, and inventory

### Drift Status

| Metric | Value |
|--------|-------|
| Defined State | active |
| Detected State | active |
| Drift | **none** |

The node is fully in sync with its declared intent. No configuration drift detected.

---

## Summary

`ai-master` is the brain, not the brawn. It runs Ansible, serves the Raphael UI on port 8090, and holds no models. All heavy inference is delegated to GPU-equipped nodes (`agx-orin`, `maynard-Z170N-Gaming-5`). Its single systemd service (`raphael-web.service`) and clean drift status make it a reliable, low-maintenance control point for the entire homelab.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 05:40 AM EST.*
