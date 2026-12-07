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

Reads the same `inventory.json` and SSHes into each node (as user `maynard`) to collect temperature sensor data. It uses a 3-second connect timeout and a 10-second overall subprocess timeout. If no sensor data is returned, it reports `"no sensor data"`. Like `cluster_health.py`, it uses a `ThreadPoolExecutor` (max 8 workers) for parallel execution.

### `check_docker.py` (Python Tool)

Checks Docker service status and lists running containers on all cluster nodes. It reads `inventory.json`, then for each node SSHes in (using a configurable `SSH_USER` and `SSH_KEY_PATH` from `config`) and runs `systemctl is-active docker` to verify the Docker daemon is running. It uses `ThreadPoolExecutor` for concurrency.

### `topology.py` (Telemetry Aggregator)

The top-level orchestrator. It calls registered tools from the `lab-runner` tool registry — specifically `cluster_health`, `cluster_temps`, and `cluster_uptime` — and parses their raw text output into structured maps. Health and temperature results are parsed via a `parse_sections` helper; uptime results are split on `:` to build a host-to-value dictionary. The aggregated data feeds the homelab's topology visualization.

---

## 3. How It Is Deployed and Wired Together

### Data Flow

```
inventory.json  ──►  cluster_health.py  ──►  topology.py
                 ──►  cluster_temps.py  ──►       │
                 ──►  check_docker.py             ▼
                                           Topology Map
```

All Python tools share a single source of truth: **`~/lab-runner/inventory.json`**. This file contains a `nodes` array where each entry carries `ip`, `hostname`, `init` (system type), and `docker` (boolean). The tools read this file at invocation time — there is no daemon or persistent process.

### Connectivity

| Aspect | Detail |
|--------|--------|
| Protocol | SSH (key-based, `BatchMode=yes`) |
| User | `maynard` (hardcoded in `cluster_temps.py`; configurable via `SSH_USER` in `check_docker.py`) |
| Timeouts | 3s connect, 10s subprocess |
| Concurrency | `ThreadPoolExecutor` — 8 workers for temps, default pool for health/Docker |

### Ansible vs. Python: When to Use Which

| Scenario | Tool |
|----------|------|
| Quick manual check from a terminal | `ansible-playbook cluster-health.yml` |
| Programmatic telemetry for topology | `lab-runner` tools via `topology.py` |
| Checking Docker specifically | `check_docker.py` |
| Temperature/hardware health | `cluster_temps.py` |

### Deployment Model

- **No systemd units or cron jobs** are defined for these tools in the provided configuration. They are invoked on-demand — either manually via `ansible-playbook` or programmatically through the `lab-runner` registry.
- The Ansible playbook lives in the `homelab-iac` repository and is run from the control node against the Ansible inventory (not `inventory.json`).
- The Python tools are self-contained scripts in `lab-runner/tools/`, registered by name in the tool registry and callable via `REGISTRY["tool_name"]["fn"]()`.

### Key Design Decisions

1. **Idempotent by design** — all checks are read-only; nothing modifies system state.
2. **Init-system awareness** — the health tool adapts to heterogeneous nodes (systemd vs. OpenRC) without separate playbooks.
3. **Graceful degradation** — missing partitions are suppressed (`2>/dev/null`), missing sensors return a fallback string, and missing inventory files produce a clear error message.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 07:29 AM EST.*
