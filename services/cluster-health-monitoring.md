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

All tasks are marked `changed_when: false`—this is a read-only diagnostic, never a state-changing operation. The playbook uses `gather_facts: yes`, so Ansible collects OS and network facts before running the checks, which can enrich output if needed.

### `cluster_health.py` — Role-Aware Health Check

This tool reads `inventory.json` and SSHes into each node concurrently using `concurrent.futures.ThreadPoolExecutor`. It is **init-system aware**:

- **OpenRC nodes** (Alpine/Gentoo): runs `rc-status --crashed` to find failed services.
- **systemd nodes**: runs `systemctl --failed --no-legend` for the same purpose.

It also checks disk usage across critical mount points (`/`, `/boot`, `/boot/efi`, `/boot/firmware`), deduplicating by filesystem and filtering out transient filesystems like `tmpfs` and `devtmpfs`. The tool registers itself in the lab-runner registry under the name `cluster_health` with the description: *"Run a fast, role-aware health check across all cluster nodes in inventory.json."*

### `cluster_temps.py` — Temperature Sensor Reader

Connects to each node via SSH (`maynard@{ip}`) with a 3-second connect timeout and 10-second overall timeout. It runs temperature sensor checks, and if no sensor data is returned, reports `"no sensor data"`. Results are formatted per-host with a header line like `=== hostname (ip) ===`. It uses a thread pool with `max_workers=8` for concurrency.

### `check_docker.py` — Docker Service & Container Status

Checks whether the Docker daemon is active on each node (`systemctl is-active docker`) and lists running containers. It reads SSH credentials (`SSH_USER`, `SSH_KEY_PATH`) from a shared `config` module and uses `BatchMode=yes` with a 3-second connect timeout. Like the other tools, it reads from `inventory.json` and processes nodes concurrently.

### `topology.py` — Telemetry Aggregator

The topology module pulls raw output from three registered tools—`cluster_health`, `cluster_temps`, and `cluster_uptime`—and parses them into structured maps. It uses a `parse_sections()` helper to break multi-host output into per-node dictionaries, enabling programmatic consumption of cluster state (e.g., for dashboards or alerting logic).

---

## 3. How It Is Deployed and Wired Together

### Data Flow

```
inventory.json
    │
    ├──► cluster_health.py ──► SSH ──► each node (concurrent)
    ├──► cluster_temps.py  ──► SSH ──► each node (concurrent)
    ├──► check_docker.py   ──► SSH ──► each node (concurrent)
    │
    └──► topology.py ──► calls registry tools ──► parsed telemetry maps
```

### Connection Details

| Parameter | Value |
|-----------|-------|
| SSH user | `maynard` (hardcoded in `cluster_temps.py`; configurable via `config.SSH_USER` in `check_docker.py`) |
| SSH key | `config.SSH_KEY_PATH` (used by `check_docker.py`) |
| Connect timeout | 3 seconds (`-o ConnectTimeout=3`) |
| Batch mode | `yes` (no interactive prompts) |
| Concurrency | `ThreadPoolExecutor` (8 workers in `cluster_temps.py`) |
| Overall timeout | 10 seconds per node (`cluster_temps.py`) |

### Inventory Structure

All Python tools read `~/lab-runner/inventory.json`, which contains a `"nodes"` array. Each node entry provides:

- `ip` — address for SSH
- `hostname` — display name
- `init` — init system (`"openrc"` or systemd)
- `docker` — boolean flag indicating Docker presence

### Invocation Paths

| Method | Command | Use Case |
|--------|---------|----------|
| Ansible | `ansible-playbook cluster-health.yml` | Quick manual sweep from the IaC repo |
| Lab-runner registry | Tool call via `REGISTRY["cluster_health"]["fn"]()` | Programmatic access, used by `topology.py` |
| Direct | `python cluster_health.py` | Ad-hoc debugging |

### No Persistent Daemon

There is no systemd timer, cron entry, or long-running service for automated periodic checks. All monitoring is **on-demand**—the operator or the topology aggregator triggers it when needed. This keeps the cluster footprint minimal and avoids stale data from scheduled runs that might execute when nodes are mid-reboot.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 23:15 UTC.*
