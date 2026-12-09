# Cluster Operations & Monitoring Scripts

## Overview

The homelab maintains a suite of operational tools and an Ansible playbook for monitoring cluster health, temperature sensors, Docker container status, and uptime across all nodes. These tools live primarily in the `lab-runner/tools/` directory and are orchestrated through a shared node inventory (`~/lab-runner/inventory.json`), enabling fast, parallel diagnostics without manual SSH into each machine.

---

## 1. What Is Installed & Configured

| Component | Location | Purpose |
|-----------|----------|---------|
| `cluster_health.py` | `lab-runner/tools/` | Role-aware health check |
| `cluster_temps.py` | `lab-runner/tools/` | CPU & GPU temperature readings |
| `check_docker.py` | `lab-runner/tools/` | Docker service & containers |
| `cluster_uptime.py` | `lab-runner/tools/` | Uptime & 1-min load average |
| `audit_node.py` | `lab-runner/tools/` | Read-only baseline & disk audit |
| `discover_nodes.py` | `lab-runner/tools/` | LAN scan to populate inventory |
| `cluster-health.yml` | `homelab-iac/playbooks/` | Ansible uptime/disk/memory checks |
| `inventory.json` | `~/lab-runner/` | Central node registry |

All Python tools share a common architectural pattern: they read `~/lab-runner/inventory.json`, fan out SSH connections in parallel using `concurrent.futures.ThreadPoolExecutor` (max 8 workers), and return formatted text results. Each tool exposes a `run(**kwargs)` entry point, indicating they are designed to be called by the lab-runner orchestration layer rather than invoked directly from the command line.

---

## 2. What Each Tool Does

### `cluster_health.py`

Performs a fast, read-only health check across all discovered cluster nodes. For each node it:

- **Detects the init system** (systemd, etc.) to tailor its probes
- **Gathers core vitals** — CPU load, memory usage, disk space, and service status
- **Returns formatted text** suitable for display or downstream parsing

This is the go-to "is everything okay?" tool. It is safe to run at any time and makes no changes.

### `cluster_temps.py`

Reports CPU and GPU temperatures in Celsius across all discovered cluster nodes. Useful for thermal monitoring, especially under load or during stress tests. Reads sensor data via SSH on each node and aggregates results into a single report.

### `check_docker.py`

Checks the status of the Docker service and lists running containers on all cluster nodes. This gives a quick fleet-wide view of container health — whether the Docker daemon is up, which containers are running, and their current state.

### `cluster_uptime.py`

Reports uptime and 1-minute load average across all nodes in `inventory.json`. A lightweight way to confirm nodes are reachable and to spot any that have recently rebooted or are under unusual load.

### `audit_node.py`

Runs a safe, read-only baseline and disk audit on a target node from `inventory.json`. This is a deeper inspection tool — it captures disk usage, partition layout, and other baseline metrics for a single node. Useful before making changes or when investigating storage issues.

### `discover_nodes.py`

Scans the local LAN to discover SSH-accessible cluster nodes. For each discovered node it detects:

- OS and init system
- Hardware specs (CPU, RAM, GPU)
- Docker status

Results are written to both `inventory.json` and `inventory.md`, keeping the central node registry up to date. This is the tool that bootstraps the inventory when new machines join the network.

### `cluster-health.yml` (Ansible Playbook)

An Ansible playbook in `homelab-iac/playbooks/` that performs uptime, disk, and memory checks across the cluster. Complements the Python tools with an infrastructure-as-code approach to health monitoring.

---

## 3. How It Is Deployed & Wired Together

### Inventory-Driven Architecture

The entire tool suite is driven by `~/lab-runner/inventory.json`. This file serves as the single source of truth for which nodes exist, their IP addresses, and their roles. Tools do not hardcode node addresses — they read the inventory at runtime.

### Parallel SSH Fan-Out

Each Python tool uses `concurrent.futures.ThreadPoolExecutor` with a maximum of 8 workers to SSH into nodes in parallel. This means a health check across the full cluster completes in roughly the time it takes to check a single node, rather than summing across all nodes sequentially.

### Orchestration Layer

Tools expose a `run(**kwargs)` entry point rather than a `__main__` CLI interface. This design indicates they are called programmatically by the lab-runner orchestration layer, which can compose multiple tools into workflows (e.g., run `discover_nodes` first, then `cluster_health` on all discovered nodes).

### Recent Orchestration Enhancements

Recent commits have added significant capabilities to the orchestration layer:

- **4-zone KV cache architecture** with thread lifecycle management and a context-aware `create_tool` gate — improving how tool results are cached and reused across sessions
- **Consecutive error capping** — the harness now caps consecutive tool parse/lint errors at 2 retries, preventing runaway error loops
- **Defensive parsing** — tool JSON and Markdown parsing now includes error recovery to handle malformed responses gracefully

### Node Inventory State

The node inventory is periodically updated (commit `258626f` refreshed the discovered node inventory state), ensuring tools always operate against current cluster membership.

### Service Bringup Integration

When new services are deployed, the **Service Bringup SOP** (`homelab-iac/runbooks/service-bringup-sop.md`) governs the process: select a node based on resource requirements, verify memory/VRAM budget, confirm port availability, and handle secrets securely. The monitoring tools in this suite are then used to verify the node's health before and after service deployment.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 06:34 AM EST.*
