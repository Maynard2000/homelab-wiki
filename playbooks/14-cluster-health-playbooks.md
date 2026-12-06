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

Reads `inventory.json` and SSHes into each node to collect temperature sensor data. It uses a `ThreadPoolExecutor` with a maximum of **8 workers** for concurrency. Each SSH connection uses `BatchMode=yes` and a `ConnectTimeout=3` seconds, with an overall subprocess timeout of **10 seconds**. If a node returns no sensor data, it reports `"no sensor data"` rather than failing. The tool is registered as `cluster_temps` in the tool registry.

### `check_docker.py` (Python Tool)

Checks the status of the Docker service and lists running containers on all cluster nodes. It reads `inventory.json`, then SSHes into each node using the configured `SSH_USER` and `SSH_KEY_PATH` (imported from `config`). The first check runs `systemctl is-active docker` to verify the Docker daemon is running. Like the other tools, it uses `ThreadPoolExecutor` for parallel execution and is registered as `check_docker`.

### `topology.py` (Telemetry Aggregator)

The top-level orchestrator that pulls data from multiple registered tools and merges it into a unified telemetry dictionary. It calls:

| Tool | Registry Key | Output |
|------|-------------|--------|
| `cluster_health` | `REGISTRY["cluster_health"]` | Failed services + disk usage per node |
| `cluster_temps` | `REGISTRY["cluster_temps"]` | Temperature readings per node |
| `cluster_uptime` | `REGISTRY["cluster_uptime"]` | Uptime values per node |

It parses each tool's raw output using `parse_sections()` (for health and temps) or simple colon-delimited splitting (for uptime), then builds a structured `dict` mapping hostnames to their respective metrics. This aggregated view is what the operator ultimately consumes.

---

## 3. How It Is Deployed and Wired Together

### Data Flow

```
inventory.json  ──►  cluster_health.py  ──┐
                 ──►  cluster_temps.py  ──┼──►  topology.py  ──►  unified telemetry dict
                 ──►  check_docker.py   ──┘
```

All Python tools share a single source of truth: **`~/lab-runner/inventory.json`**. This file contains a `"nodes"` array where each entry has at minimum `ip`, `hostname`, and `init` fields, plus optional flags like `docker: true`. The inventory is populated by a `discover_nodes` step (referenced in `cluster_temps.py`'s error message).

### SSH Wiring

Every Python tool connects to nodes over SSH using:

- **User:** `maynard` (hardcoded in `cluster_temps.py`; configurable via `SSH_USER` in `check_docker.py`)
- **Key:** `SSH_KEY_PATH` from `config` module
- **Options:** `BatchMode=yes` (no interactive prompts), `ConnectTimeout=3` seconds
- **Timeout:** 10-second subprocess limit per node

### Concurrency Model

| Tool | Concurrency | Max Workers |
|------|-------------|-------------|
| `cluster_health.py` | `concurrent.futures` | Default |
| `cluster_temps.py` | `ThreadPoolExecutor` | 8 |
| `check_docker.py` | `ThreadPoolExecutor` | Default |

### Ansible vs. Python: When to Use Which

| Scenario | Use |
|----------|-----|
| Quick manual check from terminal | `ansible-playbook cluster-health.yml` |
| Programmatic/automated telemetry | `lab-runner` tools via `topology.py` |
| Role-aware checks (OpenRC vs systemd) | `cluster_health.py` |
| Docker-specific status | `check_docker.py` |

The Ansible playbook is stateless and idempotent — it never modifies the system. The Python tools are similarly read-only but add intelligence: they adapt commands based on each node's init system and partition layout, and they aggregate results into structured data suitable for dashboards or alerting logic.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 21:24 UTC.*
