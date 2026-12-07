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

All tasks are marked `changed_when: false` — they are purely informational and never alter system state. Results are displayed via `debug` messages. The playbook uses `gather_facts: yes`, so Ansible collects OS and hardware facts before running the tasks.

### `cluster_health.py` (Python Tool)

A **role-aware** health checker that reads `~/lab-runner/inventory.json` to discover all nodes. For each node it:

1. **Detects the init system** — if a node uses OpenRC (`init: openrc`), it runs `rc-status --crashed`; otherwise it runs `systemctl --failed --no-legend` to find failed systemd units.
2. **Checks disk usage** on critical partitions (`/`, `/boot`, `/boot/efi`, `/boot/firmware`), deduplicating by filesystem and filtering out `tmpfs`/`devtmpfs` noise.

It uses `concurrent.futures` to check nodes in parallel. The tool is registered in the `lab-runner` tool registry under the name `cluster_health` and invoked programmatically.

### `cluster_temps.py` (Python Tool)

Reads `inventory.json` and SSHes into each node to collect temperature sensor data. It uses a `ThreadPoolExecutor` with a maximum of 8 workers for concurrency. Each SSH connection uses `BatchMode=yes` and a 3-second connect timeout, with an overall 10-second subprocess timeout. If no sensor data is returned, it reports `"no sensor data"`. Results are formatted per-host with a header line like `=== hostname (ip) ===`.

### `check_docker.py` (Python Tool)

Checks the status of the Docker service and lists running containers on all cluster nodes. It reads `inventory.json`, then for each node:

1. Runs `systemctl is-active docker` via SSH to verify the Docker daemon is running.
2. Uses `SSH_USER` and `SSH_KEY_PATH` imported from a shared `config` module for authentication.

Like the other tools, it uses `ThreadPoolExecutor` for parallel execution across nodes.

### `topology.py` (Telemetry Aggregator)

The top-level orchestrator that pulls data from multiple registered tools and merges it into a unified telemetry dictionary. It calls:

| Tool | Registry Key | Output Used For |
|------|-------------|-----------------|
| `cluster_health` | `REGISTRY["cluster_health"]["fn"]()` | Health map (failed services, disk) |
| `cluster_temps` | `REGISTRY["cluster_temps"]["fn"]()` | Temperature map |
| `cluster_uptime` | `REGISTRY["cluster_uptime"]["fn"]()` | Uptime map |

It parses each tool's raw string output via `parse_sections()` (for health and temps) or simple colon-delimited splitting (for uptime), then combines everything into a single `dict` keyed by hostname.

---

## 3. How It Is Deployed and Wired Together

### Inventory: The Single Source of Truth

All Python tools depend on `~/lab-runner/inventory.json`. This JSON file contains a `"nodes"` array where each entry has at minimum:

```json
{
  "ip": "192.168.x.x",
  "hostname": "node-name",
  "init": "systemd" | "openrc",
  "docker": true | false
}
```

The Ansible playbook uses its own inventory (defined in `homelab-iac`), but the Python tools are self-contained and read only from `inventory.json`.

### SSH Connectivity

All Python tools connect to nodes via SSH using:

- **User:** `maynard` (hardcoded in `cluster_temps.py`; configurable via `SSH_USER` in `config` for `check_docker.py`)
- **Key-based auth:** `BatchMode=yes` ensures no interactive password prompts
- **Timeouts:** 3-second connect timeout, 10-second overall subprocess timeout
- **No persistent connections:** Each check spawns a fresh `subprocess.run()` or `subprocess.check_output()` call

### Concurrency Model

| Tool | Concurrency Method | Max Workers |
|------|-------------------|-------------|
| `cluster_health.py` | `concurrent.futures` | Default |
| `cluster_temps.py` | `ThreadPoolExecutor` | 8 |
| `check_docker.py` | `ThreadPoolExecutor` | Default |

This means a cluster of N nodes is checked in parallel batches rather than sequentially, keeping total wall-clock time low even with many machines.

### Tool Registry Pattern

Each Python tool exports a `TOOL_NAME`, `TOOL_DESC`, and a `run(**kwargs)` function. These are registered in a central `REGISTRY` dictionary (likely in `lab-runner`'s main module). `topology.py` then calls them by key:

```python
REGISTRY["cluster_health"]["fn"]()
REGISTRY["cluster_temps"]["fn"]()
REGISTRY["cluster_uptime"]["fn"]()
```

This registry pattern means tools are decoupled — you can add new checks by dropping a new file in `lab-runner/tools/` and registering it, without modifying `topology.py`'s core logic.

### Data Flow Summary

```
inventory.json
       │
       ▼
┌──────────────────────────────────────┐
│  cluster_health.py  ──► health_raw   │
│  cluster_temps.py   ──► temps_raw    │──► topology.py ──► unified dict
│  cluster_uptime.py  ──► uptime_raw   │
└──────────────────────────────────────┘
       │
       ▼ (SSH to each node)
  Nodes respond with command output
```

### When to Use Which Layer

| Scenario | Use |
|----------|-----|
| Quick manual check from terminal | `ansible-playbook cluster-health.yml` |
| Programmatic/automated monitoring | `lab-runner` tools via `topology.py` |
| Adding a new health metric | Create new tool in `lab-runner/tools/`, register it |
| Ad-hoc Docker audit | `check_docker.py` directly |

The Ansible playbook is stateless and idempotent (no changes ever made). The Python suite is designed for repeated programmatic invocation — whether by a scheduler, a dashboard, or on-demand via the `lab-runner` CLI.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 03:14 AM EST.*
