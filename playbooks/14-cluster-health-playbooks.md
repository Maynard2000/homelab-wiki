# Cluster Health & Monitoring Playbooks

## Overview

The homelab cluster health and monitoring stack consists of two complementary layers: an **Ansible playbook** for ad-hoc, on-demand health checks across all nodes, and a **Python-based tool suite** (`lab-runner`) that provides programmatic, concurrent health telemetry. Together they give the operator a fast, role-aware picture of every node's uptime, disk usage, memory pressure, temperature sensors, failed services, and Docker container status.

---

## 1. What Is Installed / Configured

| Component | Location | Type |
|-----------|----------|------|
| `cluster-health.yml` | `homelab-iac/playbooks/` | Ansible playbook |
| `cluster_health.py` | `lab-runner/tools/` | Python tool (SSH-based) |
| `cluster_temps.py` | `lab-runner/tools/` | Python tool (SSH-based) |
| `check_docker.py` | `lab-runner/tools/` | Python tool (SSH-based) |
| `topology.py` | `lab-runner/` | Telemetry aggregator |
| `inventory.json` | `~/lab-runner/` | Node inventory (JSON) |

---

## 2. What Each Service / Component Does

### `cluster-health.yml` (Ansible Playbook)

A straightforward diagnostic playbook that runs against **all hosts** in the Ansible inventory. It performs three checks and prints the results:

| Task | Command | Purpose |
|------|---------|---------|
| Check system uptime | `uptime` | How long each node has been running |
| Check disk usage | `df -h` | Filesystem capacity and free space |
| Check memory usage | `free -h` | RAM and swap consumption |

All tasks are marked `changed_when: false` — they are purely informational and never alter system state. Results are displayed via `debug` messages. The playbook uses `gather_facts: yes`, so Ansible collects OS and hardware facts before running the tasks.

### `cluster_health.py` (Python Tool)

A **role-aware** health checker that reads `~/lab-runner/inventory.json` to discover all nodes. For each node it:

1. **Detects the init system** — if a node uses OpenRC (`init: openrc`), it runs `rc-status --crashed`; otherwise it runs `systemctl --failed --no-legend` to find failed systemd units.
2. **Checks disk usage** on critical partitions (`/`, `/boot`, `/boot/efi`, `/boot/firmware`), deduplicating by filesystem and filtering out `tmpfs`/`devtmpfs` noise.

It uses `concurrent.futures` to check nodes in parallel. The tool is registered in the `lab-runner` tool registry under the name `cluster_health` and invoked programmatically.

### `cluster_temps.py` (Python Tool)

Reads temperature sensor data from every node via SSH. It connects as `maynard@<ip>` using `BatchMode=yes` and a 3-second connect timeout, running a combined command string. If no sensor data is returned, it reports `"no sensor data"`. It uses a `ThreadPoolExecutor` with a maximum of 8 workers to query nodes concurrently.

### `check_docker.py` (Python Tool)

Checks the Docker service status and lists running containers on all cluster nodes. It reads `inventory.json`, then for each node SSHes in (using `SSH_USER` and `SSH_KEY_PATH` from a shared `config` module) and runs `systemctl is-active docker` to verify the Docker daemon is running. It also enumerates running containers.

### `topology.py` (Telemetry Aggregator)

The top-level orchestrator that pulls data from multiple registered tools and merges it into a unified telemetry dictionary:

| Tool Called | Output Parsed Into |
|-------------|--------------------|
| `cluster_health` | `health_map` (via `parse_sections`) |
| `cluster_temps` | `temps_map` (via `parse_sections`) |
| `cluster_uptime` | `uptime_map` (split on `:` delimiter) |

Each tool's raw text output is parsed into structured maps keyed by hostname, enabling downstream consumers (dashboards, alerting) to query per-node metrics.

---

## 3. How It Is Deployed and Wired Together

### Inventory: The Single Source of Truth

All Python tools depend on `~/lab-runner/inventory.json`, a JSON file with a `"nodes"` array. Each node entry contains at minimum:

| Field | Example | Used By |
|-------|---------|---------|
| `ip` | `192.168.1.x` | All tools (SSH target) |
| `hostname` | node name | All tools (label in output) |
| `init` | `"openrc"` or `"systemd"` | `cluster_health.py` (selects failed-service command) |
| `docker` | `true`/`false` | `cluster_health.py` (conditional Docker checks) |

The Ansible playbook uses its own inventory (defined in `homelab-iac`), targeting `hosts: all`.

### Execution Flow

```
┌─────────────────────────────────────────────────┐
│  Operator triggers via lab-runner CLI or API    │
└──────────────────────┬──────────────────────────┘
                       ▼
              topology.py::collect_telemetry()
                       │
        ┌──────────────┼──────────────┐
        ▼              ▼              ▼
 cluster_health   cluster_temps   cluster_uptime
   (parallel)      (parallel)      (parallel)
        │              │              │
        ▼              ▼              ▼
   SSH to nodes   SSH to nodes    SSH to nodes
        │              │              │
        └──────────────┼──────────────┘
                       ▼
              Parsed into maps
              (health_map, temps_map, uptime_map)
                       │
                       ▼
              Unified telemetry dict returned
```

### SSH Wiring

| Detail | Value |
|--------|-------|
| Auth method | Key-based (`BatchMode=yes`, explicit key path) |
| Connect timeout | 3 seconds |
| Command timeout | 10 seconds (in `cluster_temps.py`) |
| User | `maynard` (hardcoded in `cluster_temps.py`); configurable via `SSH_USER` in `check_docker.py` |
| Concurrency | `ThreadPoolExecutor` — 8 workers for temps, default pool for health |

### Ansible vs. Python: When to Use Which

| Scenario | Tool |
|----------|------|
| Quick manual check from terminal | `ansible-playbook cluster-health.yml` |
| Programmatic / automated telemetry | `lab-runner` tools via `topology.py` |
| Role-aware checks (init system, Docker) | `cluster_health.py` |
| Temperature monitoring | `cluster_temps.py` |
| Docker container audit | `check_docker.py` |

### Key Design Decisions

- **No persistent daemons** — these are on-demand tools, not continuous monitors. There are no systemd units or cron jobs involved; they are invoked only when explicitly called.
- **Idempotent by design** — the Ansible playbook uses `changed_when: false` on every task; the Python tools are read-only (no state mutations on remote nodes).
- **Graceful degradation** — if `inventory.json` is missing, tools return a clear error message. SSH failures are caught and reported rather than crashing the entire run.
- **Deduplication** — `cluster_health.py` filters disk output to unique filesystems and excludes virtual filesystems (`tmpfs`, `devtmpfs`), keeping output focused on real storage.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 17:21 UTC.*
