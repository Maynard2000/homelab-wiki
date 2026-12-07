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

Reads `inventory.json` and SSHes into each node to collect temperature sensor data. It uses a `ThreadPoolExecutor` with a maximum of 8 workers for parallelism. Each SSH connection uses `BatchMode=yes` and a 3-second connect timeout with a 10-second overall timeout. If a node returns no sensor data, it reports `"no sensor data"`. Results are formatted per-host with a header line like `=== hostname (ip) ===`.

### `check_docker.py` (Python Tool)

Checks the status of the Docker service and lists running containers on all cluster nodes. It reads `inventory.json`, then for each node:

1. Runs `systemctl is-active docker` via SSH to verify the Docker daemon is running.
2. Lists running containers on that node.

It uses `SSH_USER` and `SSH_KEY_PATH` from the `config` module for authentication, with `BatchMode=yes` and a 3-second connect timeout.

### `topology.py` (Telemetry Aggregator)

The top-level orchestrator that pulls data from multiple registered tools and merges it into a unified telemetry dictionary. It calls:

- `cluster_health` → parsed into a `health_map`
- `cluster_temps` → parsed into a `temps_map`
- `cluster_uptime` → parsed line-by-line into an `uptime_map` (splitting on `:` for host/value pairs)

Each tool's raw output is parsed via a `parse_sections` helper that understands the `=== host (ip) ===` delimited format produced by the SSH-based tools.

---

## 3. How It Is Deployed and Wired Together

### Data Flow

```
inventory.json
      │
      ├──► cluster_health.py ──► health_map
      ├──► cluster_temps.py  ──► temps_map
      ├──► check_docker.py   ──► docker status
      └──► cluster_uptime    ──► uptime_map
                                      │
                                      ▼
                               topology.py
                          (unified telemetry dict)
```

### Inventory (`inventory.json`)

Located at `~/lab-runner/inventory.json`, this JSON file is the single source of truth for node discovery. Each node entry contains at minimum:

| Field | Purpose |
|-------|---------|
| `ip` | Node IP address for SSH |
| `hostname` | Human-readable node name |
| `init` | Init system (`openrc` or `systemd`) |
| `docker` | Boolean — whether Docker is expected |

The `discover_nodes` tool (referenced in `cluster_temps.py`'s error message) populates this file.

### SSH Connectivity

All Python tools connect to nodes via SSH using:

- **User:** `maynard` (hardcoded in `cluster_temps.py`) or configurable via `SSH_USER` in `config` (used by `check_docker.py`)
- **Key:** `SSH_KEY_PATH` from the `config` module
- **Options:** `BatchMode=yes` (no interactive prompts), `ConnectTimeout=3` seconds
- **Timeout:** 10 seconds per node (in `cluster_temps.py`)

### Concurrency Model

All Python tools use `concurrent.futures` for parallel execution:

- `cluster_health.py` uses `concurrent.futures` (executor type not specified in source)
- `cluster_temps.py` uses `ThreadPoolExecutor(max_workers=8)`
- `check_docker.py` uses `ThreadPoolExecutor`

This means health checks across the entire cluster complete in roughly the time of a single slowest node, not the sum of all nodes.

### Ansible vs. Python: When to Use Which

| Scenario | Use |
|----------|-----|
| Quick manual check from terminal | `ansible-playbook cluster-health.yml` |
| Programmatic/automated telemetry | `lab-runner` tools via `topology.py` |
| Docker-specific status | `check_docker.py` |
| Temperature/hardware sensors | `cluster_temps.py` |

The Ansible playbook is simpler and stateless — ideal for ad-hoc diagnostics. The Python tool suite is role-aware (handles OpenRC vs. systemd), concurrent, and feeds into the `topology.py` aggregator for dashboarding or automated reporting.

### Tool Registry

Each Python tool registers itself with a `TOOL_NAME` constant and a `TOOL_DESC` string, plus a `run(**kwargs)` entry point. The `lab-runner` registry maps these names to their functions, allowing `topology.py` to invoke them by name without hardcoding imports.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 09:47 AM EST.*
