# Cluster Health & Monitoring Playbooks

## Overview

The homelab cluster health and monitoring stack consists of two complementary layers: an **Ansible playbook** for ad-hoc, on-demand health checks across all nodes, and a **Python-based tool suite** (`lab-runner`) that provides programmatic, concurrent health telemetry. Together they give the operator a fast, role-aware picture of every node's uptime, disk usage, memory pressure, temperature sensors, failed services, and Docker container status.

---

## 1. What Is Installed / Configured

| Component | Location | Type |
|-----------|----------|------|
| `cluster-health.yml` | `homelab-iac/playbooks/` | Ansible playbook |
| `cluster_health.py` | `lab-runner/tools/` | Python tool (SSH-based) |
| `cluster_temps.py` | `lab-runner/tools/` | Python tool (SSH-based) |
| `check_docker.py` | `lab-runner/tools/` | Python tool (SSH-based) |
| `cluster_uptime.py` | `lab-runner/tools/` | Python tool (SSH-based) |
| `audit_node.py` | `lab-runner/tools/` | Python tool (SSH-based) |
| `discover_nodes.py` | `lab-runner/tools/` | Python tool (LAN scanner) |
| `inventory.json` | `~/lab-runner/` | Node inventory (JSON) |

---

## 2. What Each Service / Component Does

### `cluster-health.yml` (Ansible Playbook)

A straightforward diagnostic playbook that runs against **all hosts** in the Ansible inventory (`homelab-iac/inventory.ini`). It performs three checks and prints the results:

| Task | Command | Purpose |
|------|---------|---------|
| Check system uptime | `uptime` | How long each node has been running |
| Check disk usage | `df -h` | Filesystem capacity and free space |
| Check memory usage | `free -h` | RAM and swap consumption |

All tasks are marked `changed_when: false` — they are purely informational and never alter system state. Each command's output is registered and displayed via `debug` messages for clear, readable reporting.

### `cluster_health.py`

Runs a fast, read-only health check across all discovered cluster nodes listed in `inventory.json`. It connects to each node via SSH and gathers key metrics concurrently, providing a consolidated health snapshot.

### `cluster_temps.py`

Reports CPU and GPU temperatures in Celsius across all discovered cluster nodes in `inventory.json`. Useful for spotting thermal issues before they cause throttling or hardware damage.

### `check_docker.py`

Checks the status of the Docker service and lists running containers on all cluster nodes. For example, it can confirm that `pihole` is running a `caddy:2-alpine` container, or that `orin-nano` is running `otterwiki` and `qdrant`.

### `cluster_uptime.py`

Reports uptime and 1-minute load average across all nodes in `inventory.json`. This gives a quick view of which nodes recently rebooted and which are under load.

### `audit_node.py`

Runs a safe, read-only baseline and disk audit on a target node from `inventory.json`. It provides a deeper per-node inspection compared to the cluster-wide tools.

### `discover_nodes.py`

Scans the local LAN to discover SSH-accessible cluster nodes, detects their OS, init system, hardware, RAM, GPU, and Docker status, then updates `inventory.json` and `inventory.md`. This is the tool that keeps the node inventory current.

---

## 3. How It Is Deployed and Wired Together

### Inventory-Driven Architecture

All Python tools share a single source of truth: **`inventory.json`** in `~/lab-runner/`. This file is populated and maintained by `discover_nodes.py`, which performs LAN scanning to find nodes. The Ansible playbook uses a separate but equivalent inventory at `homelab-iac/inventory.ini`.

### Data Flow

- **`discover_nodes.py`** → scans LAN → writes `inventory.json`
- **`cluster_health.py`**, **`cluster_temps.py`**, **`check_docker.py`**, **`cluster_uptime.py`** → read `inventory.json` → SSH to each node → collect metrics → print results
- **`audit_node.py`** → reads `inventory.json` → SSH to a single target node → deep audit
- **`cluster-health.yml`** → reads `inventory.ini` → SSH to all hosts → runs `uptime`, `df -h`, `free -h`

### Recent Changes

Recent commits have focused on hardening and expanding the tool suite:

- **`reset_sandbox`** was added as a verified tool for immutable overlayroot resets, wired into the mutating-tools confirmation gate and passing `homelab-iac` inventory with boot timestamp verification.
- **`create_tool`** received hardened fence/think stripping and syntax retry logic.
- **`pi4-worker-01`** was renamed to **`worker-01`** in telemetry metadata, triage, and inventory.
- A **180-second background hang-watchdog** was wired into task heartbeats and the ticket engine.

### Key Design Principles

- All cluster tools are **read-only** — they never modify node state.
- Tools operate **concurrently** across nodes for speed.
- The Ansible playbook is a lightweight complement for quick ad-hoc checks without needing the Python tool suite.
- Node discovery is automated via LAN scanning, keeping the inventory self-maintaining.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 02:19 PM EST.*
