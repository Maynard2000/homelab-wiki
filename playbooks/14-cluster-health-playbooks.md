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
| `topology.py` | `lab-runner/` | Telemetry aggregator |
| `inventory.json` | `~/lab-runner/` | Node inventory (JSON) |

---

## 2. What Each Service / Component Does

### `cluster-health.yml` (Ansible Playbook)

A straightforward diagnostic playbook that runs against **all hosts** in the Ansible inventory. It performs three checks and prints the results:

| Task | Command | Purpose |
|------|---------|---------|
| Check system uptime | `uptime` | How long each node has been running |
| Check disk usage | `df -h` | Filesystem capacity and free space |
| Check memory usage | `free -h` | RAM and swap consumption |

All tasks are marked `changed_when: false` — they are purely informational and never alter system state. Results are displayed via `debug` messages.

### `cluster_health.py` (Python Tool)

A **role-aware** health checker that reads `~/lab-runner/inventory.json` to discover all nodes. For each node it:

1. **Detects the init system** — if a node uses OpenRC (`init: openrc`), it runs `rc-status --crashed`; otherwise it runs `systemctl --failed --no-legend` to find failed systemd units.
2. **Checks disk usage** on critical partitions (`/`, `/boot`, `/boot/efi`, `/boot/firmware`), deduplicating by filesystem and filtering out `tmpfs`/`devtmpfs` noise.

This tool is registered in the `lab-runner` tool registry and invoked programmatically.

### `cluster_temps.py` (Python Tool)

Collects **temperature sensor data** from every node via SSH. It:

- Connects as user `maynard` with a 3-second connect timeout and 10-second overall timeout.
- Uses `concurrent.futures.ThreadPoolExecutor` with up to **8 parallel workers** for speed.
- Returns formatted sections per host (`=== hostname (ip) ===`) with sensor output, or `"no sensor data"` if unavailable.

### `check_docker.py` (Python Tool)

Verifies Docker health across the cluster:

- Checks whether the `docker` systemd service is **active** on each node (`systemctl is-active docker`).
- Lists running containers.
- Reads SSH credentials (`SSH_USER`, `SSH_KEY_PATH`) from a shared `config` module.
- Iterates over all nodes in `inventory.json`.

### `topology.py` (Telemetry Aggregator)

The **orchestration layer** that combines multiple tools into a unified telemetry snapshot:

1. Calls `cluster_health`, `cluster_temps`, and `cluster_uptime` from the tool registry.
2. Parses each tool's raw output into structured maps (host → value).
3. Returns a consolidated dictionary suitable for display or alerting.

---

## 3. How It Is Deployed and Wired Together

### Inventory-Driven Architecture

All Python tools share a single source of truth: **`~/lab-runner/inventory.json`**. This file contains a `nodes` array where each entry holds:

| Field | Purpose |
|-------|---------|
| `ip` | Node IP address for SSH |
| `hostname` | Human-readable node name |
| `init` | Init system (`openrc` or systemd) |
| `docker` | Boolean — whether Docker is expected |

The inventory is populated by a `discover_nodes` tool (referenced in `cluster_temps.py`'s error message).

### SSH Connectivity

All Python tools connect via SSH with:

- **BatchMode=yes** — no interactive prompts; fails immediately if auth fails.
- **ConnectTimeout=3** — short timeout to avoid hanging on unreachable nodes.
- **Key-based auth** — `SSH_KEY_PATH` from the shared config (or default SSH agent).
- **User**: `maynard` (seen in `cluster_temps.py`; `check_docker.py` uses `SSH_USER` from config).

### Execution Model

```
┌─────────────────────────────────────────────────┐
│  topology.py  (collect_telemetry)               │
│                                                 │
│  ┌───────────────┐  ┌──────────────┐           │
│  │cluster_health │  │cluster_temps │  ...      │
│  │   .py         │  │   .py        │           │
│  └──────┬────────┘  └──────┬───────┘           │
│         │                   │                   │
│         ▼                   ▼                   │
│  inventory.json ──► ThreadPoolExecutor (8)      │
│         │                   │                   │
│         ▼                   ▼                   │
│   SSH → node 1          SSH → node N           │
└─────────────────────────────────────────────────┘
```

- Tools are **registered** in a `REGISTRY` dictionary (keyed by tool name, with a `fn` callable).
- `topology.py` calls them sequentially, then **parses** the raw text output into per-host maps using `parse_sections()`.
- Individual tools use `ThreadPoolExecutor` internally for parallel SSH fan-out.

### Ansible Layer

The `cluster-health.yml` playbook is run manually or via CI with:

```bash
ansible-playbook homelab-iac/playbooks/cluster-health.yml
```

It targets `hosts: all` from the Ansible inventory (separate from `inventory.json`), gathers facts, and prints uptime/disk/memory. This serves as a **quick manual check** or integration point for Ansible-driven automation, while the Python tools provide the programmatic, concurrent alternative.

### Data Flow Summary

| Step | Actor | Action |
|------|-------|--------|
| 1 | Operator / scheduler | Triggers playbook or calls `topology.collect_telemetry()` |
| 2 | `topology.py` | Invokes registered tools from `REGISTRY` |
| 3 | Each tool | Reads `inventory.json`, fans out SSH checks in parallel |
| 4 | Cluster nodes | Execute commands (`systemctl`, `df`, `uptime`, sensors) |
| 5 | Each tool | Collects stdout/stderr, formats per-host sections |
| 6 | `topology.py` | Parses sections into structured maps, returns telemetry dict |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 11:46 UTC.*
