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

Reads `inventory.json` and SSHes into every node to collect temperature sensor data. It uses a 3-second connect timeout and a 10-second overall timeout, connecting as `maynard@<ip>`. If no sensor data is returned, it reports `"no sensor data"`. Results are gathered concurrently via a `ThreadPoolExecutor` with up to 8 workers.

### `check_docker.py` (Python Tool)

Checks the status of the Docker service and lists running containers on all cluster nodes. It reads `inventory.json`, then for each node SSHes in (using a configurable `SSH_USER` and `SSH_KEY_PATH` from `config`) and runs `systemctl is-active docker` to verify the daemon is running. It uses `BatchMode=yes` and a 3-second connect timeout for fast, non-interactive checks.

### `topology.py` (Telemetry Aggregator)

The top-level orchestrator. It calls into the tool registry to collect raw output from `cluster_health`, `cluster_temps`, and `cluster_uptime`, then parses each result into structured maps:

- **Health map** — parsed from `cluster_health` output sections.
- **Temps map** — parsed from `cluster_temps` output sections.
- **Uptime map** — built by splitting each line on `:` to extract `host → value` pairs.

This gives downstream consumers (dashboards, alerting, or the operator) a unified, machine-readable view of cluster state.

---

## 3. How It Is Deployed and Wired Together

### Data Flow

```
inventory.json
      │
      ▼
┌─────────────────────────────────────────────┐
│  lab-runner tool registry                   │
│                                             │
│  cluster_health ──► SSH to each node        │
│  cluster_temps  ──► SSH to each node        │
│  check_docker   ──► SSH to each node        │
│  cluster_uptime ──► SSH to each node        │
└─────────────────────────────────────────────┘
      │
      ▼
  topology.py  ──►  parse_sections() / split
      │
      ▼
  Structured maps (health, temps, uptime)
```

### Connectivity Details

| Aspect | Detail |
|--------|--------|
| **Protocol** | SSH (key-based auth, `BatchMode=yes`) |
| **User** | `maynard` (hardcoded in `cluster_temps.py`); configurable via `SSH_USER` in `check_docker.py` |
| **Timeouts** | 3s connect, 10s overall (temps); 3s connect (docker) |
| **Concurrency** | `ThreadPoolExecutor` — 8 workers for temps; `concurrent.futures` for health |
| **Inventory source** | `~/lab-runner/inventory.json` — JSON with a `"nodes"` array containing `ip`, `hostname`, `init`, `docker` fields |

### Ansible vs. Python: When to Use Which

| Scenario | Tool |
|----------|------|
| Quick manual check from a terminal | `ansible-playbook cluster-health.yml` |
| Programmatic / automated telemetry | `lab-runner` tools via `topology.py` |
| Role-aware checks (OpenRC vs systemd) | `cluster_health.py` |
| Docker-specific status | `check_docker.py` |
| Temperature monitoring | `cluster_temps.py` |

### Deployment Model

- **No systemd units or daemons** are involved in this layer. The Ansible playbook is invoked on demand (`ansible-playbook homelab-iac/playbooks/cluster-health.yml`). The Python tools are invoked programmatically through the `lab-runner` registry — they are not long-running services.
- **No persistent state** is written. All checks are read-only; results are returned as strings or parsed dicts for immediate consumption.
- **The inventory file** (`inventory.json`) is the single source of truth for node discovery. If it doesn't exist, the tools bail out with a message to run `discover_nodes` first.

---

## Summary

This monitoring layer is intentionally lightweight: no Prometheus, no Grafana, no agents. It leverages SSH and standard Linux utilities (`uptime`, `df`, `free`, `systemctl`, `sensors`) to gather health data on demand, with concurrency to keep wall-clock time low across the cluster. The Ansible playbook serves as the human-friendly entry point; the Python tools serve as the programmatic backbone that `topology.py` aggregates into actionable cluster telemetry.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 23:21 UTC.*
