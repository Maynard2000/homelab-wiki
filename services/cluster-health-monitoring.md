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

It also checks disk usage across critical mount points (`/`, `/boot`, `/boot/efi`, `/boot/firmware`), deduplicating by filesystem and filtering out transient filesystems like `tmpfs` and `devtmpfs`. The SSH connection uses `BatchMode=yes` and a 3-second connect timeout to avoid hanging on unreachable nodes.

### `cluster_temps.py` — Temperature Sensor Reader

Similar architecture to `cluster_health.py`: it reads `inventory.json`, fans out SSH commands to every node via a thread pool (`max_workers=8`), and collects temperature sensor data. Each node is queried as `maynard@{ip}` with a 10-second subprocess timeout. If no sensor data is returned, it reports `"no sensor data"` rather than failing.

### `check_docker.py` — Docker Service & Container Status

This tool checks two things on every node that has Docker:

1. **Service status**: runs `systemctl is-active docker` to confirm the Docker daemon is running.
2. **Container listing**: enumerates running containers.

It reads SSH credentials (`SSH_USER`, `SSH_KEY_PATH`) from a shared `config` module, uses `BatchMode=yes` with a 3-second timeout, and processes nodes concurrently via `ThreadPoolExecutor`.

### `topology.py` — Telemetry Aggregator

The topology module acts as a **data joiner**. It calls into the lab-runner tool registry (`REGISTRY`) to invoke `cluster_health`, `cluster_temps`, and `cluster_uptime`, then parses their structured output into maps keyed by hostname. This aggregated view feeds higher-level dashboards or decision logic elsewhere in the lab-runner system.

---

## 3. How It Is Deployed and Wired Together

### Data Flow

```
inventory.json ──► cluster_health.py ──┐
               ──► cluster_temps.py  ──┼──► topology.py ──► aggregated telemetry
               ──► check_docker.py   ──┘
                                              │
                                              ▼
                                     lab-runner registry / UI
```

### SSH Wiring

All Python tools share a common SSH pattern:

| Parameter | Value |
|-----------|-------|
| User | `maynard` (or `SSH_USER` from config) |
| Auth | Key-based (`SSH_KEY_PATH`), `BatchMode=yes` |
| Connect timeout | 3 seconds |
| Subprocess timeout | 10 seconds |
| Concurrency | `ThreadPoolExecutor` (8 workers for temps, default for others) |

### Inventory as Single Source of Truth

`~/lab-runner/inventory.json` is the authoritative node list. Each node entry contains:

- `ip` — address for SSH
- `hostname` — display name
- `init` — init system (`openrc` or `systemd`)
- `docker` — boolean flag indicating Docker presence

The Ansible playbook uses its own inventory (standard Ansible hosts/groups), while the Python tools exclusively consume `inventory.json`.

### Invocation Paths

| Method | Trigger | Scope |
|--------|---------|-------|
| `ansible-playbook cluster-health.yml` | Manual operator action | All Ansible-managed hosts |
| `lab-runner` tool registry | On-demand via lab-runner interface | All nodes in `inventory.json` |
| `topology.py` | Programmatic call from lab-runner | Aggregates all health tools |

### No Persistent Daemon

There is no systemd timer, cron job, or long-running service configured for these checks. They are **pull-based diagnostics**—the operator or lab-runner invokes them when a status check is needed. This keeps the cluster footprint minimal and avoids alert fatigue from unsolicited output.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 01:01 AM EST.*
