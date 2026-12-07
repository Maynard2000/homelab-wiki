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

It also checks disk usage across critical mount points (`/`, `/boot`, `/boot/efi`, `/boot/firmware`), deduplicating by filesystem and filtering out transient filesystems like `tmpfs` and `devtmpfs`. The tool registers itself in the lab-runner registry under the name `cluster_health`.

### `cluster_temps.py` — Temperature Sensor Reader

Connects to each node via SSH (`maynard@{ip}`) with a 3-second connect timeout and 10-second overall timeout. It runs hardware sensor checks, returning `"no sensor data"` if nothing is reported. Results are collected concurrently with a thread pool of up to 8 workers.

### `check_docker.py` — Docker Service & Container Status

For every node in `inventory.json`, this tool SSHes in using the configured `SSH_USER` and `SSH_KEY_PATH` (imported from `config`), then runs `systemctl is-active docker` to verify the Docker daemon is running. It also lists running containers. Like the other tools, it uses `ThreadPoolExecutor` for parallel execution.

### `topology.py` — Telemetry Aggregator

This is the glue layer. It calls into the lab-runner tool registry to invoke `cluster_health`, `cluster_temps`, and `cluster_uptime`, then parses their structured output into per-host maps. The result is a unified telemetry dictionary that can power dashboards or alerting logic.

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
│  cluster_health ──► SSH ──► each node       │
│  cluster_temps  ──► SSH ──► each node       │
│  check_docker   ──► SSH ──► each node       │
│  cluster_uptime ──► SSH ──► each node       │
└─────────────────────────────────────────────┘
      │
      ▼
  topology.py  (aggregates all results)
      │
      ▼
  Unified telemetry dict
```

### SSH Wiring

All Python tools share a common SSH pattern:

| Parameter | Value |
|-----------|-------|
| User | `maynard` (or `SSH_USER` from config) |
| Auth | Key-based (`SSH_KEY_PATH`), `BatchMode=yes` |
| Connect timeout | 3 seconds |
| Execution timeout | 10 seconds |
| Concurrency | `ThreadPoolExecutor` (up to 8 workers) |

### Inventory Structure

`~/lab-runner/inventory.json` is the single source of truth. Each node entry contains:

- `ip` — address for SSH
- `hostname` — display name
- `init` — `"openrc"` or `"systemd"` (drives which failed-service command to run)
- `docker` — boolean flag indicating whether Docker is expected

### Ansible Path

The Ansible playbook operates independently of the Python tools. It uses the standard Ansible inventory (not `inventory.json`) and is invoked manually:

```bash
ansible-playbook homelab-iac/playbooks/cluster-health.yml
```

It requires no special configuration beyond SSH access to all hosts defined in the Ansible inventory.

### No Persistent Services

Neither layer runs as a daemon or scheduled job. Both are **pull-based, on-demand diagnostics**—the operator triggers them when a health snapshot is needed. The `topology.py` aggregator can be called programmatically by other lab-runner components that need a current cluster picture.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 03:08 AM EST.*
