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

### `cluster_temps.py` — Temperature Sensor Sweep

Follows the same concurrent SSH pattern as `cluster_health.py`. It connects to each node as `maynard@{ip}`, runs sensor-reading commands, and returns formatted output per host. If a node returns no sensor data, it gracefully reports `"no sensor data"`. A 10-second timeout prevents slow or unresponsive nodes from blocking the sweep.

### `check_docker.py` — Docker Service & Container Status

Reads `inventory.json` and SSHes into each node using credentials from `config.py` (`SSH_USER`, `SSH_KEY_PATH`). It runs `systemctl is-active docker` to verify the Docker daemon is running, then lists running containers. This gives a quick view of which workloads are alive across the cluster.

### `topology.py` — Telemetry Aggregator

This is the **glue layer**. It calls the registered tools (`cluster_health`, `cluster_temps`, `cluster_uptime`) from the lab-runner tool registry, parses their structured output into per-host maps, and merges them into a unified telemetry dictionary. This is what powers any dashboard or summary view that needs a consolidated cluster picture.

---

## 3. How It Is Deployed and Wired Together

### Data Flow

```
inventory.json  ──►  cluster_health.py  ──┐
                 ──►  cluster_temps.py  ──┼──►  topology.py  ──►  unified telemetry
                 ──►  cluster_uptime.py ──┘
                 ──►  check_docker.py  ──────►  (standalone output)

Ansible inventory  ──►  cluster-health.yml  ──►  debug output per host
```

### Inventory: The Single Source of Truth

`~/lab-runner/inventory.json` is the shared data file for all Python tools. It contains a `nodes` array where each entry carries:

| Field | Purpose |
|-------|---------|
| `ip` | SSH target address |
| `hostname` | Human-readable node name |
| `init` | `"openrc"` or `"systemd"` — drives which service-check command runs |
| `docker` | Boolean flag indicating whether Docker is present |

The Ansible playbook uses its own inventory (defined in `homelab-iac`), so the two systems are independent but cover the same cluster.

### SSH Wiring

All Python tools connect via SSH with consistent hardening:

- **`BatchMode=yes`** — no interactive password prompts; fails fast if auth is broken.
- **`ConnectTimeout=3`** — abandons unreachable nodes in 3 seconds.
- **`ThreadPoolExecutor(max_workers=8)`** — up to 8 nodes checked in parallel, keeping full-cluster sweeps fast even with many machines.
- **User**: `maynard` (hardcoded in `cluster_temps.py`; configurable via `config.py` for `check_docker.py`).

### Tool Registry Integration

Each Python tool exposes a `TOOL_NAME`, `TOOL_DESC`, and a `run(**kwargs)` function. The lab-runner tool registry discovers and loads these automatically. `topology.py` then calls them by name through `REGISTRY["tool_name"]["fn"]()`, parses their section-delimited output (`=== hostname (ip) ===`), and builds structured maps for downstream consumption.

### Invocation

| Method | Command | Use Case |
|--------|---------|----------|
| Ansible | `ansible-playbook cluster-health.yml` | Quick manual sweep with debug output |
| Lab-runner registry | Invoke `cluster_health`, `cluster_temps`, or `check_docker` by name | Programmatic or conversational health checks |
| Topology | Call `collect_telemetry()` in `topology.py` | Aggregated dashboard data |

These tools are **on-demand only**—no cron, no systemd timer, no background daemon. The operator triggers them when situational awareness is needed.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 08:34 PM EST.*
