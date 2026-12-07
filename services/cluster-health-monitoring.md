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

It also checks disk usage across critical mount points (`/`, `/boot`, `/boot/efi`, `/boot/firmware`), deduplicating by filesystem and filtering out transient filesystems like `tmpfs` and `devtmpfs`. The SSH connection uses `BatchMode=yes` and a `ConnectTimeout=3` to avoid hanging on unreachable nodes, with a 10-second subprocess timeout.

### `cluster_temps.py` — Temperature Sensor Reader

Follows the same concurrent SSH pattern as `cluster_health.py`. It reads `inventory.json`, fans out to all nodes via a thread pool (`max_workers=8`), and collects hardware temperature sensor data. If no sensor data is available on a node, it reports `"no sensor data"` rather than failing.

### `check_docker.py` — Docker Service & Container Status

Imports `SSH_USER` and `SSH_KEY_PATH` from a shared `config` module. For each node in `inventory.json`, it SSHes in and runs `systemctl is-active docker` to verify the Docker daemon is running, then lists running containers. This gives a quick view of which workloads are active across the cluster.

### `topology.py` — Telemetry Aggregator

This is the **orchestration layer**. It pulls raw output from three registered tools—`cluster_health`, `cluster_temps`, and `cluster_uptime`—via the lab-runner `REGISTRY`, then parses and merges the results into a unified telemetry dictionary. It uses a `parse_sections` helper to split multi-node output into per-host maps, making it easy to correlate health, temperature, and uptime data for any single node.

---

## 3. How It Is Deployed and Wired Together

### Data Flow

```
inventory.json
      │
      ▼
┌─────────────────────────────────────────────┐
│  lab-runner tool registry (REGISTRY dict)   │
│                                             │
│  cluster_health  ──► SSH ──► each node      │
│  cluster_temps   ──► SSH ──► each node      │
│  check_docker    ──► SSH ──► each node      │
│  cluster_uptime  ──► SSH ──► each node      │
└──────────────────┬──────────────────────────┘
                   │ raw text output
                   ▼
             topology.py
         (parse & merge into
          unified telemetry dict)
```

### SSH Wiring

All Python tools share a common SSH pattern:

| Parameter | Value | Source |
|-----------|-------|--------|
| User | `maynard` (or `SSH_USER` from config) | Hardcoded or `config.py` |
| Auth | Key-based (`SSH_KEY_PATH`) | `config.py` |
| Timeout | `ConnectTimeout=3`, subprocess `timeout=10` | Hardcoded in each tool |
| Mode | `BatchMode=yes` (no interactive prompts) | Hardcoded |
| Concurrency | `ThreadPoolExecutor(max_workers=8)` | Hardcoded |

### Inventory

`~/lab-runner/inventory.json` is the single source of truth for node metadata. Each node entry contains at minimum:

- `ip` — address for SSH
- `hostname` — display name
- `init` — `"openrc"` or `"systemd"` (drives which failed-service command to run)
- `docker` — boolean flag indicating whether Docker is expected

### Deployment Model

There is **no systemd timer, cron job, or daemon** configured for automatic periodic execution. All tools are invoked on demand:

- **Ansible path**: `ansible-playbook homelab-iac/playbooks/cluster-health.yml` — runs against all hosts in the Ansible inventory.
- **Python path**: tools are registered in the lab-runner `REGISTRY` and called programmatically or via the lab-runner CLI. `topology.py` aggregates their output into a single view.

This on-demand model keeps the cluster lean—no background processes consuming resources—while still providing instant, comprehensive health visibility whenever the operator needs it.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 05:15 AM EST.*
