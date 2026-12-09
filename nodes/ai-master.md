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

- **ansible** — the orchestration engine itself, enabling this node to push playbooks to every other registered host.
- **Git** — version-control client for pulling/pushing the `homelab-iac` repository and wiki content.
- **Python 3 + pip** — runtime for Raphael's tool harness and any Python-based automation.

### Phase 2 — Raphael Web Service

The `raphael-web.service` systemd unit is deployed to `/etc/systemd/system/`. It starts the Raphael web application on port **8090**, bound to all interfaces so it is reachable from any node on the `192.168.1.0/24` network.

---

## How It Wires Together

### Data Flow

1. **Operator → Raphael Web (`:8090`)** — The operator interacts with the lab through the browser-based Raphael UI.
2. **Raphael → Ansible** — Raphael invokes Ansible playbooks from `~/homelab-iac/playbooks/` targeting the appropriate nodes.
3. **Ansible → All Nodes** — Playbooks SSH into each registered node (e.g., `agx-orin`, `maynard-Z170N-Gaming-5`, `orin-nano`) to deploy services, update configs, and restart systemd units.

### Key Paths

- **IaC Repository:** `~/homelab-iac/` — contains all playbooks, inventory, and role definitions.
- **Inventory:** `~/homelab-iac/inventory.json` — the authoritative node registry.
- **Profile:** `profile_infra.yaml` — canonical state definition used for drift detection.

### Network Position

`ai-master` sits on `192.168.1.102` with a 1 Gb/s wired connection. It does not serve inference traffic; all LLM workloads are offloaded to GPU-equipped nodes (`agx-orin` on `:8080`, `maynard-Z170N-Gaming-5` on `:8080`). This node only handles orchestration traffic—SSH, HTTP to Raphael, and Git operations.

---

## Drift Status

| Defined | Detected | Drift |
|---------|----------|-------|
| Active | Active | **None** |

The node is fully aligned with its declared intent. No configuration drift has been observed.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 05:00 PM EST.*
