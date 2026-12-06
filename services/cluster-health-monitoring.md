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

Connects to each node via SSH (user `maynard`, batch mode, 3-second connect timeout) and reads hardware temperature sensors. Results are collected concurrently using a `ThreadPoolExecutor` with up to 8 workers. If no sensor data is available, it returns `"no sensor data"` for that node.

### `check_docker.py` — Docker Container Status

Uses SSH keys from `config.py` (`SSH_USER`, `SSH_KEY_PATH`) to connect to each node. It checks whether the Docker service is active (`systemctl is-active docker`) and lists running containers. Like the other tools, it reads from `inventory.json` and operates concurrently.

### `topology.py` — Telemetry Aggregator

The topology module pulls results from the tool registry (`REGISTRY`), calling `cluster_health`, `cluster_temps`, and `cluster_uptime` functions. It parses the raw output into structured maps (host → value) so that a unified cluster view can be assembled programmatically.

---

## 3. How It Is Deployed and Wired Together

### Data Flow

```
inventory.json (node list: ip, hostname, init, docker flag)
        │
        ├──► cluster_health.py ──► SSH to each node ──► failed services + disk
        ├──► cluster_temps.py  ──► SSH to each node ──► sensor temps
        ├──► check_docker.py   ──► SSH to each node ──► Docker status
        │
        └──► topology.py ──► calls registry functions ──► merged telemetry maps
```

### Connection Details

| Parameter | Value |
|-----------|-------|
| SSH user (Python tools) | `maynard` (hardcoded in `cluster_temps.py`); configurable via `config.SSH_USER` in `check_docker.py` |
| SSH key | `config.SSH_KEY_PATH` (used by `check_docker.py`) |
| Connect timeout | 3 seconds |
| Command timeout | 10 seconds (`cluster_temps.py`) |
| Concurrency | `ThreadPoolExecutor(max_workers=8)` |
| Batch mode | `BatchMode=yes` (no interactive prompts) |

### Ansible Execution

The playbook is invoked manually:

```bash
ansible-playbook homelab-iac/playbooks/cluster-health.yml
```

It uses `gather_facts: yes`, so Ansible collects OS and network facts before running the diagnostic commands. Output is displayed via `debug` tasks—useful for a quick terminal sweep but not persisted anywhere.

### Python Tool Registry

Each Python tool exports a `TOOL_NAME`, `TOOL_DESC`, and a `run(**kwargs)` function. These are registered in the lab-runner tool registry, making them callable by name from the lab-runner interface or from `topology.py`. The tools share a single source of truth: `~/lab-runner/inventory.json`, which must exist (produced by a `discover_nodes` step) before any health check can run.

### Key Design Decisions

- **No persistent monitoring daemon**: These are on-demand tools, not a continuous Prometheus/Grafana stack. The operator triggers checks when needed.
- **Init-system branching**: The `init` field in `inventory.json` drives which service-check command runs, allowing heterogeneous nodes (Alpine with OpenRC alongside systemd distros) to coexist.
- **Filesystem deduplication**: The `df` command in `cluster_health.py` uses `awk '!seen[$1]++'` to avoid reporting the same filesystem multiple times when it's mounted at several paths.
- **Graceful degradation**: Missing inventory returns a clear error message; unreachable nodes time out after 3 seconds rather than hanging.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 11:39 UTC.*
