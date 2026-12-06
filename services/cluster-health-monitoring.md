# Cluster Health & Monitoring

## Overview

The homelab maintains cluster health through two complementary layers: an **Ansible playbook** for ad-hoc, on-demand health sweeps across all nodes, and a **Python-based tool suite** inside `lab-runner` that provides programmatic, role-aware health checks with concurrent SSH execution. Together they give the operator a fast, reliable picture of uptime, disk, memory, temperatures, failed services, and Docker container status across every machine in the cluster.

---

## 1. What Is Installed / Configured

| Layer | Artifact | Location |
|-------|----------|----------|
| Ansible | `cluster-health.yml` playbook | `homelab-iac/playbooks/` |
| Python tool | `cluster_health.py` | `lab-runner/tools/` |
| Python tool | `cluster_temps.py` | `lab-runner/tools/` |
| Python tool | `check_docker.py` | `lab-runner/tools/` |
| Topology aggregator | `topology.py` | `lab-runner/` |
| Inventory | `inventory.json` | `~/lab-runner/inventory.json` |

No dedicated systemd service or cron job is referenced in the current codebase for periodic execution—these tools are invoked on demand through the lab-runner tool registry or manually via `ansible-playbook`.

---

## 2. What Each Component Does

### Ansible Playbook — `cluster-health.yml`

A straightforward diagnostic playbook that runs against **all hosts** in the Ansible inventory. It performs three checks and prints results:

| Task | Command | Purpose |
|------|---------|---------|
| System uptime | `uptime` | Confirms nodes are up and shows how long |
| Disk usage | `df -h` | Flags full or nearly-full filesystems |
| Memory usage | `free -h` | Detects memory pressure or swap thrashing |

All tasks are marked `changed_when: false`—this is a read-only diagnostic, never a state-changing operation.

### `cluster_health.py` — Role-Aware Health Check

This tool reads `inventory.json` and SSHes into each node concurrently. It is **init-system aware**:

- **OpenRC nodes** (Alpine/Gentoo): runs `rc-status --crashed` to find failed services.
- **systemd nodes**: runs `systemctl --failed --no-legend` for the same purpose.

It also checks disk usage across critical mount points (`/`, `/boot`, `/boot/efi`, `/boot/firmware`), deduplicating by filesystem and filtering out transient filesystems like `tmpfs` and `devtmpfs`.

### `cluster_temps.py` — Temperature Monitoring

Connects to each node via SSH (user `maynard`, batch mode, 3-second connect timeout) and reads hardware temperature sensors. Results are returned per-host with a 10-second subprocess timeout. If no sensor data is available, it reports `"no sensor data"`.

### `check_docker.py` — Docker Container Status

Uses SSH (with a configurable key path and user from `config.py`) to run `systemctl is-active docker` on each node, then lists running containers. This gives the operator a quick view of which containers are alive across the cluster.

### `topology.py` — Telemetry Aggregator

The `collect_telemetry()` function pulls output from three registered tools—`cluster_health`, `cluster_temps`, and `cluster_uptime`—parses their sectioned output into structured maps, and merges them into a unified topology view. This is the data source for any dashboard or status display.

---

## 3. How It Is Deployed and Wired Together

### Inventory as the Single Source of Truth

All Python tools read from `~/lab-runner/inventory.json`. Each node entry contains at minimum:

| Field | Example | Used By |
|-------|---------|---------|
| `ip` | `192.168.1.x` | All tools (SSH target) |
| `hostname` | node name | All tools (display label) |
| `init` | `openrc` or `systemd` | `cluster_health.py` (failed-service check) |
| `docker` | `true`/`false` | `check_docker.py` (skip non-Docker nodes) |

The Ansible playbook uses the separate Ansible inventory (hosts file), targeting `hosts: all`.

### Execution Model

```
┌─────────────────────────────────────────────────┐
│  Operator invokes tool via lab-runner registry  │
│  or runs: ansible-playbook cluster-health.yml   │
└────────────────────┬────────────────────────────┘
                     │
        ┌────────────▼────────────────┐
        │  inventory.json (nodes[])   │
        └────────────┬────────────────┘
                     │
     ┌───────────────┼───────────────┐
     ▼               ▼               ▼
 cluster_health  cluster_temps  check_docker
 (ThreadPool     (ThreadPool    (ThreadPool
  max_workers=8)  max_workers=8) executor)
     │               │               │
     ▼               ▼               ▼
  SSH to each    SSH to each    SSH to each
  node (concurrent) node (concurrent) node (concurrent)
```

Each Python tool uses `concurrent.futures.ThreadPoolExecutor` (up to 8 workers) to fan out SSH commands in parallel, keeping total wall-clock time low even with many nodes.

### SSH Configuration

| Tool | User | Auth | Timeout |
|------|------|------|---------|
| `cluster_health.py` | (from inventory) | implicit | — |
| `cluster_temps.py` | `maynard` | `BatchMode=yes` | 3s connect, 10s total |
| `check_docker.py` | `SSH_USER` from `config.py` | `SSH_KEY_PATH` from `config.py`, `BatchMode=yes` | 3s connect |

### Tool Registry Integration

Each Python tool exposes a `TOOL_NAME`, `TOOL_DESC`, and a `run(**kwargs)` function. The lab-runner registry discovers and loads these automatically. `topology.py` then calls them by name via `REGISTRY["cluster_health"]["fn"]()` to build the aggregated telemetry map.

### Data Flow Summary

1. **On-demand invocation** — operator triggers a tool or playbook.
2. **Inventory lookup** — node list is read from `inventory.json` (Python) or Ansible inventory (playbook).
3. **Concurrent SSH fan-out** — commands execute in parallel across all nodes.
4. **Output parsing** — raw stdout is sectioned per-host (`=== hostname (ip) ===`).
5. **Aggregation** — `topology.py` merges health, temps, and uptime into a single structured dict for display or further processing.

This design keeps the monitoring layer lightweight: no agents on nodes, no persistent daemons, just SSH and standard Linux utilities executed on demand.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 15:16 UTC.*
