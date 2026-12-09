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

### Phase 2 — Raphael Runner

The `raphael-web` service is deployed as a systemd unit (`raphael-web.service`), enabled at boot, and bound to port **8090**. It serves the web dashboard that operators use to monitor lab health, trigger orchestrations, and interact with the AI stack.

---

## How It Wires Together

### Network Position

`ai-master` sits at `192.168.1.102` on the lab's Gigabit Ethernet segment. It communicates with all other nodes via SSH (standard port 22) to execute Ansible playbooks. Its only inbound service port is **8090** for the Raphael web UI.

### Orchestration Flow

1. **Inventory source:** `~/homelab-iac/inventory.json` defines every registered node and its endpoint details (IP, SSH port, FQDN).
2. **Playbook execution:** `ai-master` runs playbooks from `~/homelab-iac/playbooks/` targeting specific hosts (e.g., `playbooks/z170n.yml` for the inference node, `playbooks/ai-master.yml` for itself).
3. **Service deployment pattern:** Each target node receives its service via Ansible—files are copied, systemd units are templated, and services are started/enabled.
4. **Verification:** Post-deployment, the service status and logs are checked. Health checks confirm the service is running.

### Relationship to Inference Nodes

`ai-master` does **not** run any LLM inference. The inference workloads live on:

- `maynard-Z170N-Gaming-5` — GTX 1080 Ti, runs `llama-server` on port 8080
- `agx-orin` — Jetson AGX Orin, runs `llama-server` on port 8080

`ai-master` orchestrates their configuration but routes no model traffic through itself.

### Drift Status

Per `profile_infra.yaml`, `ai-master` reports **zero drift**—defined roles and detected roles are in perfect alignment. The node is active, stable, and requires no remediation.

---

## Recent Changes

Recent commits touching this node's ecosystem include:

- **Orchestrator enhancements:** 4-zone KV cache architecture, thread lifecycle management, and context-aware tool gating (`350d283`)
- **Harness hardening:** Consecutive tool parse/lint errors capped at 2 retries (`44e802c`)
- **Wiki guard:** Centralized path/markdown linting with mobile table enforcement (`c1c32d0`, `5c1e1ca`)
- **Inventory refresh:** Discovered node inventory state updated (`258626f`)

These changes reflect ongoing refinement of the orchestration layer that `ai-master` executes, rather than modifications to the node's own service footprint.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 07:41 AM EST.*
