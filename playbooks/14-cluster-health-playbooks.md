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

Reads `inventory.json` and SSHes into each node to collect temperature sensor data. It uses a `ThreadPoolExecutor` with a maximum of **8 workers** for concurrency. Each SSH connection uses `BatchMode=yes` and a `ConnectTimeout=3` seconds, with an overall subprocess timeout of **10 seconds**. If no sensor data is returned, it reports `"no sensor data"`. The tool is registered as `cluster_temps` in the registry.

### `check_docker.py` (Python Tool)

Checks the status of the Docker service and lists running containers on all cluster nodes. It reads `inventory.json`, then for each node:

1. SSHes in using the configured `SSH_USER` and `SSH_KEY_PATH` (imported from `config`).
2. Runs `systemctl is-active docker` to verify the Docker daemon is running.
3. Lists running containers on each node.

Like the other tools, it uses `ThreadPoolExecutor` for parallel execution. It is registered as `check_docker` in the tool registry.

### `topology.py` (Telemetry Aggregator)

The top-level orchestrator. It calls multiple tools from the registry and **merges their output into a unified telemetry map**:

| Tool Called | Output Variable | Parsing |
|-------------|----------------|---------|
| `cluster_health` | `health_raw` → `health_map` | Parsed via `parse_sections()` |
| `cluster_temps` | `temps_raw` → `temps_map` | Parsed via `parse_sections()` |
| `cluster_uptime` | `uptime_raw` → `uptime_map` | Split on `:` per line into host/value pairs |

Each tool is invoked only if it exists in the registry (`if "cluster_health" in REGISTRY`), making the aggregator resilient to missing tools.

---

## 3. How It Is Deployed and Wired Together

### Data Flow

```
inventory.json
      │
      ▼
┌─────────────────────────────────────────────┐
│              lab-runner tools               │
│                                             │
│  cluster_health.py ──► SSH ──► each node    │
│  cluster_temps.py  ──► SSH ──► each node    │
│  check_docker.py   ──► SSH ──► each node    │
│                                             │
│         All results feed into               │
│              topology.py                    │
│         (aggregated telemetry map)          │
└─────────────────────────────────────────────┘
```

### Connection Details

All Python tools connect to nodes via **SSH** using:

- **User:** `maynard` (hardcoded in `cluster_temps.py`; configurable via `SSH_USER` in `check_docker.py`)
- **Key:** `SSH_KEY_PATH` from `config` module
- **Options:** `BatchMode=yes` (no interactive prompts), `ConnectTimeout=3` seconds
- **Concurrency:** `ThreadPoolExecutor` with up to 8 workers

### Inventory

All tools depend on `~/lab-runner/inventory.json`, a JSON file containing a `"nodes"` array. Each node entry provides:

| Field | Purpose |
|-------|---------|
| `ip` | SSH target address |
| `hostname` | Display name in output |
| `init` | Init system (`openrc` or systemd) |
| `docker` | Boolean — whether Docker is present |

### Ansible Path

The `cluster-health.yml` playbook is independent of the Python tools. It runs via `ansible-playbook` against the Ansible inventory (not `inventory.json`), targeting `hosts: all`. It is an on-demand diagnostic — not scheduled or automated — used when the operator wants a quick manual check.

### Key Design Decisions

- **No systemd units or cron jobs** — these are all on-demand tools, not persistent services.
- **Fail-safe execution** — every task uses `changed_when: false` (Ansible) or `|| true` (shell), ensuring no check ever causes a failure cascade.
- **Init-system awareness** — the health tool adapts to heterogeneous nodes (OpenRC vs. systemd) rather than assuming a single init system.
- **Registry pattern** — tools self-register via `TOOL_NAME` and `TOOL_DESC` constants, allowing `topology.py` to discover and invoke them dynamically without hard-coded imports.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 02:34 PM EST.*
