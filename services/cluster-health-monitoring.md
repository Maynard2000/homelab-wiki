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

Connects to each node via SSH (user `maynard`, batch mode, 3-second connect timeout) and reads hardware temperature sensors. Results are returned per-node with a 10-second subprocess timeout. If no sensor data is available, it reports `"no sensor data"`.

### `check_docker.py` — Docker Container Status

Uses the lab-runner `config` module for `SSH_USER` and `SSH_KEY_PATH`. For each node in `inventory.json`, it:

1. Checks whether the Docker service is active via `systemctl is-active docker`.
2. Lists running containers.

This gives a quick view of which workloads are up across the cluster.

### `topology.py` — Telemetry Aggregator

The topology module pulls results from three registered tools—`cluster_health`, `cluster_temps`, and `cluster_uptime`—and parses their output into structured maps. It uses a `parse_sections` helper to break multi-node output into per-host dictionaries, producing a unified telemetry view of the cluster.

---

## 3. How It Is Deployed and Wired Together

### Execution Model

All tools are **on-demand**, not scheduled. There is no systemd timer, cron entry, or daemon in the current codebase. The operator triggers them in two ways:

| Method | Command | Scope |
|--------|---------|-------|
| Ansible | `ansible-playbook cluster-health.yml` | All hosts in Ansible inventory |
| Lab-runner registry | Tool invocation via `lab-runner` | All nodes in `inventory.json` |

### Data Flow

```
inventory.json (~/lab-runner/)
        │
        ├──► cluster_health.py ──── SSH ──► each node
        ├──► cluster_temps.py ───── SSH ──► each node
        ├──► check_docker.py ────── SSH ──► each node
        │
        └──► topology.py (aggregates results from registry)
```

### Concurrency

The Python tools use `concurrent.futures.ThreadPoolExecutor` with `max_workers=8` to check nodes in parallel. Each SSH connection uses `BatchMode=yes` (no interactive prompts) and a 3-second `ConnectTimeout` to avoid hanging on unreachable hosts.

### SSH Details

| Parameter | Value | Source |
|-----------|-------|--------|
| User | `maynard` (hardcoded in `cluster_temps.py`) or `SSH_USER` from `config` (in `check_docker.py`) | Per-tool |
| Key path | `SSH_KEY_PATH` from `config` module | `check_docker.py` |
| Batch mode | `yes` | All Python tools |
| Connect timeout | 3 seconds | All Python tools |
| Subprocess timeout | 10 seconds | `cluster_temps.py` |

### Inventory

`inventory.json` lives at `~/lab-runner/inventory.json` and contains a `"nodes"` array. Each node entry carries:

- `ip` — address for SSH
- `hostname` — display name
- `init` — init system (`"openrc"` or systemd)
- `docker` — boolean flag indicating Docker presence

This single inventory file drives all Python tools. The Ansible playbook uses its own inventory (standard Ansible hosts/groups), so the two systems are independent but cover the same cluster.

### Tool Registry Integration

Each Python tool exposes a `TOOL_NAME`, `TOOL_DESC`, and a `run(**kwargs)` function. The lab-runner registry discovers and loads these, making them callable programmatically. `topology.py` then calls them by name from the registry to build a consolidated cluster view.

---

## Summary

The monitoring stack is intentionally lightweight: no persistent daemons, no alerting pipeline, no database. It is a set of fast, parallel, read-only checks that the operator runs when they want a snapshot. The Ansible playbook covers the simplest case (uptime, disk, memory for all hosts). The Python tools add init-system awareness, temperature sensors, Docker status, and a topology aggregator that stitches everything into one picture—all driven from a single `inventory.json`.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 13:28 UTC.*
