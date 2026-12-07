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

It also checks disk usage across critical mount points (`/`, `/boot`, `/boot/efi`, `/boot/firmware`), deduplicating by filesystem and filtering out transient filesystems like `tmpfs` and `devtmpfs` via an `awk`/`grep` pipeline. The tool registers itself in the lab-runner registry as `cluster_health` with a description: *"Run a fast, role-aware health check across all cluster nodes in inventory.json."*

### `cluster_temps.py` — Temperature Sensor Reader

Connects to each node over SSH (as user `maynard`, with `BatchMode=yes` and a 3-second connect timeout) and reads hardware temperature sensors. Results are gathered concurrently with a thread pool of up to 8 workers. If a node returns no sensor data, the output gracefully reports `"no sensor data"`. Each result is formatted as a section header (`=== hostname (ip) ===`) followed by the raw sensor output.

### `check_docker.py` — Docker Service & Container Status

Imports `SSH_USER` and `SSH_KEY_PATH` from a shared `config` module, then SSHes into every node listed in `inventory.json`. For each node it runs `systemctl is-active docker` to confirm the Docker daemon is running, and lists running containers. Like the other tools, it uses `ThreadPoolExecutor` for concurrent execution.

### `topology.py` — Telemetry Aggregator

This is the **glue layer**. The `collect_telemetry()` function pulls raw output from three registered tools—`cluster_health`, `cluster_temps`, and `cluster_uptime`—then parses each into structured maps:

- Health and temperature output is parsed via `parse_sections()` (splitting on the `=== host ===` delimiters).
- Uptime output is parsed by splitting on `:` to build a `host → value` map.

This aggregated telemetry feeds the lab-runner's topology awareness, giving the operator a unified view of cluster state.

---

## 3. How It Is Deployed and Wired Together

### Data Flow

```
inventory.json  ──►  cluster_health.py  ──┐
                 ──►  cluster_temps.py  ──┼──►  topology.py  ──►  unified telemetry
                 ──►  cluster_uptime.py ──┘
                 ──►  check_docker.py  ──►  (standalone output)

Ansible inventory  ──►  cluster-health.yml  ──►  debug output (manual)
```

### SSH & Authentication

All Python tools use **SSH with key-based auth** (`BatchMode=yes`, `ConnectTimeout=3`). The `check_docker.py` tool explicitly references `SSH_USER` and `SSH_KEY_PATH` from `config.py`. The `cluster_temps.py` tool hardcodes user `maynard`. All SSH calls have a **10-second subprocess timeout** to prevent hangs.

### Concurrency Model

Every Python tool uses `concurrent.futures.ThreadPoolExecutor` to fan out SSH checks across nodes in parallel. `cluster_temps.py` caps at `max_workers=8`; the others use the default pool sizing. This keeps sweep times low even as the cluster grows.

### Tool Registry Integration

Each Python tool exposes a `TOOL_NAME`, `TOOL_DESC`, and a `run(**kwargs)` entry point. These are registered in the lab-runner's `REGISTRY` dictionary, making them callable by name from the lab-runner interface or from `topology.py`'s `collect_telemetry()`.

### Inventory as Single Source of Truth

`~/lab-runner/inventory.json` is the canonical node list for all Python tools. Each node entry contains at minimum: `ip`, `hostname`, `init` (openrc or systemd), and optionally `docker` (boolean). The Ansible playbook uses its own inventory format but targets the same physical machines.

### Invocation

| Method | Command | Use Case |
|--------|---------|----------|
| Manual Ansible | `ansible-playbook cluster-health.yml` | Quick ad-hoc sweep |
| Lab-runner tool call | Invoke `cluster_health`, `cluster_temps`, or `check_docker` by name | Programmatic / interactive |
| Topology aggregation | `topology.py` → `collect_telemetry()` | Unified dashboard data |

No automated scheduling (cron, systemd timer) is currently configured—these are **on-demand diagnostics** invoked by the operator or by the lab-runner agent when queried.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 09:41 AM EST.*
