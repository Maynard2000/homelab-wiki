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

It also checks disk usage across critical mount points (`/`, `/boot`, `/boot/efi`, `/boot/firmware`), deduplicating by filesystem and filtering out transient filesystems like `tmpfs` and `devtmpfs`. The SSH connection uses `BatchMode=yes` and a `ConnectTimeout=3` to avoid hanging on unreachable nodes.

### `cluster_temps.py` — Temperature Sensor Reader

Follows the same concurrent SSH pattern. It connects to each node as user `maynard` and runs sensor-reading commands (the exact command is assembled from a `checks` list). If no sensor data is returned, it reports `"no sensor data"`. Results are formatted per-host with hostname and IP headers.

### `check_docker.py` — Docker Service & Container Status

Imports `SSH_USER` and `SSH_KEY_PATH` from a shared `config` module. For each node in `inventory.json`, it:

1. Checks whether the Docker service is active via `systemctl is-active docker`.
2. Lists running containers.

Uses `BatchMode=yes` and `ConnectTimeout=3` for fast, non-interactive SSH.

### `topology.py` — Telemetry Aggregator

This is the **glue layer**. It pulls raw output from three registered tools—`cluster_health`, `cluster_temps`, and `cluster_uptime`—and parses their section-delimited output into structured maps (`health_map`, `temps_map`, `uptime_map`). This enables programmatic consumption of cluster state, such as feeding a dashboard or triggering alerts.

---

## 3. How It Is Deployed and Wired Together

### Data Flow

```
inventory.json
      │
      ├──► Ansible (cluster-health.yml)
      │       └─ SSH to all hosts → uptime, df, free → debug output
      │
      └──► lab-runner tool registry
              ├── cluster_health.py  ──► concurrent SSH → failed services + disk
              ├── cluster_temps.py   ──► concurrent SSH → temperature sensors
              ├── check_docker.py    ──► concurrent SSH → Docker status
              └── topology.py        ──► aggregates all three → structured maps
```

### SSH Connection Details

| Parameter | Value | Used By |
|-----------|-------|---------|
| User | `maynard` (hardcoded in `cluster_temps.py`) or `SSH_USER` from `config` | Python tools |
| Key path | `SSH_KEY_PATH` from `config` | `check_docker.py` |
| Batch mode | `BatchMode=yes` | All Python tools |
| Connect timeout | `3` seconds | All Python tools |
| Command timeout | `10` seconds | `cluster_temps.py` |
| Concurrency | `ThreadPoolExecutor(max_workers=8)` | `cluster_temps.py`, `cluster_health.py` |

### Inventory Structure

All Python tools read from `~/lab-runner/inventory.json`, which contains a `nodes` array. Each node object carries:

- `ip` — address for SSH
- `hostname` — display name
- `init` — init system (`"openrc"` or systemd)
- `docker` — boolean flag indicating Docker presence

### Invocation

- **Ansible**: `ansible-playbook homelab-iac/playbooks/cluster-health.yml`
- **Python tools**: invoked via the lab-runner tool registry (each tool exposes a `run(**kwargs)` function and declares `TOOL_NAME` / `TOOL_DESC` for discovery).
- **Topology**: calls registered tools by name from `REGISTRY`, parses their output, and returns a unified telemetry dictionary.

No systemd timers, cron jobs, or automated scheduling are configured—these are **on-demand diagnostic tools** invoked by the operator or by `topology.py` when a status snapshot is needed.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 11:48 AM EST.*
