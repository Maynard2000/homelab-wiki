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

Collects **temperature sensor data** from every node via SSH. It connects as `maynard@<ip>` using `BatchMode=yes` (no interactive password prompts) with a 3-second connect timeout and a 10-second overall subprocess timeout. If a node returns no sensor data, it reports `"no sensor data"`. Results are formatted per-host with a header like `=== hostname (ip) ===`. It also uses `ThreadPoolExecutor` with a maximum of 8 workers for parallelism.

### `check_docker.py` (Python Tool)

Checks the **Docker service status** and lists running containers on all cluster nodes. It reads `inventory.json`, then for each node SSHes in (using `SSH_USER` and `SSH_KEY_PATH` from a shared `config` module) and runs `systemctl is-active docker` to verify the daemon is running. Like the other tools, it uses `ThreadPoolExecutor` for concurrent execution.

### `topology.py` (Telemetry Aggregator)

The **top-level orchestrator** that pulls data from multiple registered tools and merges it into a unified telemetry dictionary. It calls:

- `cluster_health` → parsed into a `health_map`
- `cluster_temps` → parsed into a `temps_map`
- `cluster_uptime` → parsed line-by-line into an `uptime_map` (splitting on `:` to extract host and value)

Each tool's raw output is passed through a `parse_sections` helper (for health and temps) or a simple line-split (for uptime) to produce structured maps keyed by hostname.

---

## 3. How It Is Deployed and Wired Together

### Inventory: The Single Source of Truth

All Python tools depend on `~/lab-runner/inventory.json`. This file contains a `"nodes"` array where each entry has at minimum:

| Field | Purpose |
|-------|---------|
| `ip` | Node IP address for SSH |
| `hostname` | Human-readable node name |
| `init` | Init system (`openrc` or systemd) |
| `docker` | Boolean — whether Docker is present |

The Ansible playbook uses its own inventory (defined in `homelab-iac`), but the Python tools are entirely self-contained around `inventory.json`.

### SSH Connectivity

All Python tools connect to nodes over SSH with hardened options:

- **`BatchMode=yes`** — prevents interactive prompts; fails immediately if auth is unavailable.
- **`ConnectTimeout=3`** — 3-second timeout to skip unreachable nodes quickly.
- **`SSH_KEY_PATH`** — key-based authentication (used by `check_docker.py` via the shared `config` module).
- **User `maynard`** — the SSH user for `cluster_temps.py`.

### Concurrency Model

Every Python tool uses `concurrent.futures.ThreadPoolExecutor` (or `ThreadPoolExecutor` with `max_workers=8` in `cluster_temps.py`) to fan out SSH checks across all nodes simultaneously. This keeps total wall-clock time low even as the cluster grows.

### Tool Registry & Invocation

Tools register themselves via `TOOL_NAME` and `TOOL_DESC` module-level constants. The `lab-runner` framework maintains a `REGISTRY` dictionary mapping tool names to their `fn` (the `run()` function). `topology.py` calls these registry entries directly:

```
REGISTRY["cluster_health"]["fn"]()
REGISTRY["cluster_temps"]["fn"]()
REGISTRY["cluster_uptime"]["fn"]()
```

### Data Flow Summary

```
inventory.json
      │
      ├──► cluster_health.py ──► health_raw ──► parse_sections() ──► health_map
      ├──► cluster_temps.py  ──► temps_raw  ──► parse_sections() ──► temps_map
      ├──► cluster_uptime    ──► uptime_raw ──► line-split on ":"  ──► uptime_map
      └──► check_docker.py   ──► (standalone output)
                              │
                              ▼
                        topology.py
                   collect_telemetry() → unified dict
```

### Ansible vs. Python: When to Use Which

| Scenario | Use |
|----------|-----|
| Quick manual check from terminal | `ansible-playbook cluster-health.yml` |
| Programmatic / automated telemetry | `lab-runner` tools via `topology.py` |
| Need Docker status | `check_docker.py` (not in the Ansible playbook) |
| Need temperature sensors | `cluster_temps.py` (not in the Ansible playbook) |
| Need init-system-aware failed-service detection | `cluster_health.py` (smarter than the Ansible playbook) |

The Ansible playbook is the simpler, always-available baseline. The Python suite adds role-awareness, Docker checks, temperature monitoring, and structured output suitable for automation or dashboarding.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 13:34 UTC.*
