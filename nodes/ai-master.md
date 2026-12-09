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

The `raphael-web` service is deployed as a systemd unit (`raphael-web.service`), configured to start on boot and listen on port **8090**. This provides the web-based dashboard for lab operations.

---

## How It Is Wired Together

### Network Position

`ai-master` sits at `192.168.1.102` on the lab's Gigabit Ethernet segment. It acts as the **Ansible control node**, SSH-ing into every other registered node to apply configuration. Its network interface (`eno1`) is a standard Intel I219-V at 1000 Mb/s—sufficient for orchestration traffic but not designed for bulk data transfer.

### Orchestration Flow

1. **Inventory source:** `~/homelab-iac/inventory.json` defines all nodes and their endpoints.
2. **Playbook execution:** `ai-master` runs playbooks from `~/homelab-iac/playbooks/` targeting each node by hostname.
3. **Service bring-up SOP:** Per the runbook, services are deployed by creating the service directory on the target node, applying the relevant Ansible playbook, starting the service via systemd, and verifying health.

### Relationship to Other Nodes

| Node | IP | Role |
|------|----|------|
| `ai-master` | `192.168.1.102` | Control plane / orchestrator |
| `maynard-Z170N-Gaming-5` | *(inventory)* | Tier-1 inference (GTX 1080 Ti) |
| `agx-orin` | *(inventory)* | Tier-2 edge AI (Jetson AGX Orin) |

`ai-master` does **not** run `llama-server` or any inference workload. It delegates all GPU work to the nodes above. Its only user-facing service is `raphael-web` on port 8090.

### Drift Status

Per `profile_infra.yaml`, `ai-master` reports **zero drift**—defined roles and detected roles are in perfect alignment. No models are loaded on this node (`loaded_models: []`), confirming it is purely a control-plane host.

---

## Summary

`ai-master` is the brain, not the muscle. It runs Ansible, hosts the Raphael dashboard on port 8090, and keeps every other node in the lab configured correctly. With 16 GB RAM, a 6-core i5-8500T, and no GPU, it is intentionally minimal—doing exactly one job well.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 10:48 AM EST.*
