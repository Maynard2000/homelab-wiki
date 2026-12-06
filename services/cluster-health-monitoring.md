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

Connects to each node via SSH (user `maynard`, batch mode, 3-second connect timeout) and reads hardware temperature sensors. Results are collected concurrently using a thread pool (max 8 workers). If a node has no sensors or the connection fails, it reports `"no sensor data"`.

### `check_docker.py` — Docker Service & Container Status

For nodes that have Docker installed, this tool:

1. Checks whether the Docker service is active (`systemctl is-active docker`).
2. Lists running containers.

It uses the SSH key and user defined in `config.py` (`SSH_USER`, `SSH_KEY_PATH`) and reads the node list from `inventory.json`.

### `topology.py` — Telemetry Aggregator

The `collect_telemetry()` function pulls raw output from three registered tools—`cluster_health`, `cluster_temps`, and `cluster_uptime`—then parses them into structured maps:

- **`health_map`**: parsed from section-delimited health output.
- **`temps_map`**: parsed from section-delimited temperature output.
- **`uptime_map`**: parsed from `host: value` lines in uptime output.

This gives the lab-runner a unified, queryable view of cluster state.

---

## 3. How It Is Deployed and Wired Together

### Inventory as the Single Source of Truth

All Python tools depend on `~/lab-runner/inventory.json`, which contains a `nodes` array. Each node entry carries:

| Field | Example Use |
|-------|-------------|
| `ip` | SSH target address |
| `hostname` | Display label in output |
| `init` | Determines whether to use OpenRC or systemd commands |
| `docker` (bool) | Whether to run Docker checks |

This file is produced by a `discover_nodes` tool (referenced in `cluster_temps.py`'s error message) and serves as the canonical node registry.

### SSH Connectivity

All remote checks use **SSH with batch mode** (`-o BatchMode=yes`) and short timeouts (3 seconds connect, 10 seconds total for temps). Authentication relies on:

- Key-based auth via `SSH_KEY_PATH` from `config.py` (for `check_docker.py`).
- Default SSH agent/key config (for `cluster_temps.py`, which connects as `maynard@<ip>`).

### Concurrency Model

The Python tools use `concurrent.futures.ThreadPoolExecutor` (up to 8 workers) to fan out SSH checks in parallel, keeping total execution time low even with multiple nodes.

### Execution Flow

```
┌─────────────────────────────────────────────────┐
│  Operator invokes tool via lab-runner registry   │
└──────────────────────┬──────────────────────────┘
                       ▼
┌─────────────────────────────────────────────────┐
│  Tool reads inventory.json → node list           │
└──────────────────────┬──────────────────────────┘
                       ▼
┌─────────────────────────────────────────────────┐
│  ThreadPoolExecutor fans out SSH checks          │
│  (health / temps / docker / uptime)             │
└──────────────────────┬──────────────────────────┘
                       ▼
┌─────────────────────────────────────────────────┐
│  Results returned as formatted strings           │
│  → topology.py parses into structured maps      │
└─────────────────────────────────────────────────┘
```

### Ansible Path (Alternative)

The `cluster-health.yml` playbook is invoked directly:

```bash
ansible-playbook -i <inventory> homelab-iac/playbooks/cluster-health.yml
```

It targets `hosts: all`, gathers facts, and runs the three diagnostic commands sequentially per host. This is useful for quick manual checks or integration into broader Ansible workflows.

---

## Summary

The monitoring stack is lightweight and dependency-free—pure shell commands over SSH, no agents or daemons required on the nodes themselves. The Ansible playbook serves as a simple manual sweep, while the Python tools provide faster, concurrent, role-aware checks that feed into the lab-runner's topology awareness. Both paths rely on the same `inventory.json` for node discovery, keeping the system consistent and easy to maintain.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 11:30 UTC.*
