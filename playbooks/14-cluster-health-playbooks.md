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

Reads the same `inventory.json` and SSHes into each node to collect temperature sensor data. It uses a `ThreadPoolExecutor` with a maximum of **8 workers** for concurrency. Each SSH connection uses `BatchMode=yes` and a `ConnectTimeout=3` seconds, with an overall subprocess timeout of **10 seconds**. If no sensor data is returned, it reports `"no sensor data"` for that node. The tool is registered as `cluster_temps` in the registry.

### `check_docker.py` (Python Tool)

Checks the status of the Docker service and lists running containers on all cluster nodes. It reads `inventory.json`, then for each node:

1. SSHes in using a configured `SSH_USER` and `SSH_KEY_PATH` (imported from `config`).
2. Runs `systemctl is-active docker` to verify the Docker daemon is running.
3. Lists running containers on that node.

Like the other tools, it uses `ThreadPoolExecutor` for parallel execution and is registered as `check_docker`.

### `topology.py` (Telemetry Aggregator)

The top-level orchestrator that pulls data from multiple registered tools and merges it into a unified telemetry dictionary. It calls:

| Tool | Registry Key | Output |
|------|-------------|--------|
| `cluster_health` | `REGISTRY["cluster_health"]` | Health/disk/service data |
| `cluster_temps` | `REGISTRY["cluster_temps"]` | Temperature readings |
| `cluster_uptime` | `REGISTRY["cluster_uptime"]` | Uptime values |

It parses each tool's raw output into structured maps (`health_map`, `temps_map`, `uptime_map`) using a `parse_sections` helper, then combines them into a single telemetry dictionary for downstream consumption.

---

## 3. How It Is Deployed and Wired Together

### Data Flow

```
inventory.json  ──────────────────────────────────────┐
      │                                               │
      ▼                                               ▼
cluster_health.py ──► REGISTRY["cluster_health"]     │
cluster_temps.py  ──► REGISTRY["cluster_temps"]      │
check_docker.py   ──► REGISTRY["check_docker"]       │
      │                                               │
      ▼                                               │
topology.py  ◄── collect_telemetry()                 │
      │                                               │
      ▼                                               │
  Unified telemetry dict                             │
                                                     │
Ansible inventory ──► cluster-health.yml             │
                     (ad-hoc, manual run)            │
```

### Inventory as the Single Source of Truth

All Python tools depend on `~/lab-runner/inventory.json`. This file contains a `nodes` array where each entry carries:

| Field | Purpose |
|-------|---------|
| `ip` | Node IP address for SSH |
| `hostname` | Human-readable node name |
| `init` | Init system (`openrc` or systemd) |
| `docker` | Boolean — whether Docker is present |

The Ansible playbook uses its own inventory (defined in `homelab-iac`), targeting `hosts: all`.

### SSH Wiring

All Python tools connect to nodes via SSH with consistent hardening:

- **`BatchMode=yes`** — no interactive prompts; fails immediately if auth is unavailable.
- **`ConnectTimeout=3`** — 3-second connection timeout to avoid hanging on unreachable nodes.
- **`check_docker.py`** additionally specifies an explicit `SSH_KEY_PATH` from the `config` module, while `cluster_temps.py` connects as `maynard@{ip}`.

### Concurrency Model

Every Python tool uses `concurrent.futures.ThreadPoolExecutor` to check nodes in parallel rather than sequentially. `cluster_temps.py` caps workers at 8; the others use the default pool sizing. This keeps total check time bounded even as the cluster grows.

### Tool Registry Pattern

Each tool module exports a `TOOL_NAME`, `TOOL_DESC`, and a `run(**kwargs)` function. These are registered into a central `REGISTRY` dictionary inside `lab-runner`. The `topology.py` aggregator then calls `REGISTRY["tool_name"]["fn"]()` to invoke them by name, decoupling the tools from the aggregator and making it easy to add new health checks without modifying `topology.py`.

### When to Use Which

| Scenario | Use |
|----------|-----|
| Quick manual check from terminal | `ansible-playbook cluster-health.yml` |
| Programmatic / automated telemetry | `topology.py` → `collect_telemetry()` |
| Check a single concern (temps, Docker, services) | Individual tool (`cluster_temps`, `check_docker`, `cluster_health`) |

The Ansible playbook is stateless and manual — ideal for interactive debugging. The Python tool suite is designed for repeated, automated invocation and structured output consumption.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 08:47 PM EST.*
