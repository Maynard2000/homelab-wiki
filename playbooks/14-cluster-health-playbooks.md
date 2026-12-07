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

Reads `inventory.json` and SSHes into each node to collect temperature sensor data. It uses a `ThreadPoolExecutor` with a maximum of 8 workers for concurrency. Each SSH connection uses `BatchMode=yes` and a 3-second connect timeout with a 10-second overall subprocess timeout. If a node returns no sensor data, it reports `"no sensor data"`. The tool connects as user `maynard@{ip}`.

### `check_docker.py` (Python Tool)

Checks the status of the Docker service and lists running containers on all cluster nodes. It reads `inventory.json`, then for each node:

1. Runs `systemctl is-active docker` via SSH to verify the Docker daemon is running.
2. Lists running containers on that node.

It uses `SSH_USER` and `SSH_KEY_PATH` imported from a shared `config` module, with `BatchMode=yes` and a 3-second connect timeout.

### `topology.py` (Telemetry Aggregator)

The top-level aggregator that pulls data from multiple registered tools to build a unified cluster picture. It calls:

| Tool | Output Variable | Parsing |
|------|----------------|---------|
| `cluster_health` | `health_raw` → `health_map` | Parsed via `parse_sections()` |
| `cluster_temps` | `temps_raw` → `temps_map` | Parsed via `parse_sections()` |
| `cluster_uptime` | `uptime_raw` → `uptime_map` | Split on `:` delimiter per line |

Each tool is looked up by name in the `REGISTRY` dictionary. If a tool is not registered, it gracefully falls back to an empty string. The parsed maps are returned as a structured `dict` for downstream consumption.

---

## 3. How It Is Deployed and Wired Together

### Data Flow Architecture

```
inventory.json (node list: ip, hostname, init, docker flag)
        │
        ├──► cluster_health.py ──► failed services + disk usage
        ├──► cluster_temps.py ───► temperature sensor readings
        ├──► check_docker.py ────► Docker service + container status
        │
        └──► topology.py (aggregator)
                │
                ├── REGISTRY["cluster_health"]
                ├── REGISTRY["cluster_temps"]
                └── REGISTRY["cluster_uptime"]
                        │
                        ▼
                  Unified telemetry dict
```

### Connection Details

| Aspect | Detail |
|--------|--------|
| **Protocol** | SSH (all Python tools) |
| **Authentication** | Key-based (`SSH_KEY_PATH` from config); `BatchMode=yes` prevents interactive prompts |
| **Timeouts** | 3-second connect timeout; 10-second subprocess timeout (temps tool) |
| **Concurrency** | `ThreadPoolExecutor` — up to 8 workers (temps), `concurrent.futures` (health) |
| **User** | `maynard` (hardcoded in `cluster_temps.py`); configurable via `SSH_USER` in `check_docker.py` |

### Ansible vs. Python Tooling

The Ansible playbook (`cluster-health.yml`) is the **manual, operator-driven** path — you run it when you want a quick snapshot. It targets `hosts: all` from the Ansible inventory and uses standard Ansible modules (`command`, `debug`).

The Python tools are the **programmatic, automated** path. They are registered in `lab-runner`'s tool registry and can be invoked by `topology.py` or other automation. They read from `~/lab-runner/inventory.json` (a separate inventory from Ansible's), use raw SSH via `subprocess`, and return structured text that `topology.py` can parse into maps.

### Key Design Decisions

- **Init-system awareness**: `cluster_health.py` checks the `init` field per node in inventory, so OpenRC-based nodes (e.g., Alpine, Void) get `rc-status --crashed` instead of a failing `systemctl` call.
- **Partition filtering**: The disk check uses `df -hP` with `awk` deduplication and `grep -vE` to exclude virtual filesystems, keeping output focused on real storage.
- **Graceful degradation**: `topology.py` checks for tool existence in the registry before calling; `cluster_temps.py` returns `"no sensor data"` rather than erroring on nodes without sensors.
- **No state mutation**: Both the Ansible playbook (`changed_when: false`) and the Python tools (read-only commands) are strictly observational — they never modify the cluster.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 01:08 AM EST.*
