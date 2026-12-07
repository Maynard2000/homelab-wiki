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

Reads the same `inventory.json` and SSHes into each node to collect temperature sensor data. It uses a `ThreadPoolExecutor` with a maximum of **8 workers** for parallelism. Each SSH connection uses `BatchMode=yes` and a `ConnectTimeout=3` seconds, with an overall subprocess timeout of **10 seconds**. If no sensor data is returned, it reports `"no sensor data"` as a fallback. The SSH user is `maynard`.

### `check_docker.py` (Python Tool)

Checks the status of the Docker service and lists running containers on all cluster nodes. It reads `inventory.json`, then for each node:

1. Runs `systemctl is-active docker` via SSH to confirm the Docker daemon is running.
2. Imports `SSH_USER` and `SSH_KEY_PATH` from a shared `config` module for authentication.

Like the other tools, it uses `ThreadPoolExecutor` for concurrent node checks.

### `topology.py` (Telemetry Aggregator)

The top-level aggregator that pulls data from multiple registered tools and merges it into a unified telemetry dictionary:

| Tool Called | Output Variable | Parsing |
|-------------|----------------|---------|
| `cluster_health` | `health_raw` → `health_map` | Parsed via `parse_sections()` |
| `cluster_temps` | `temps_raw` → `temps_map` | Parsed via `parse_sections()` |
| `cluster_uptime` | `uptime_raw` → `uptime_map` | Split on `:` delimiter per line |

Each tool is looked up by name in the `REGISTRY` dictionary. If a tool is not registered, it is skipped gracefully (returns empty string).

---

## 3. How It Is Deployed and Wired Together

### Data Flow Architecture

```
inventory.json (~/lab-runner/)
        │
        ├──► cluster_health.py ──► SSH to each node ──► failed services + disk
        ├──► cluster_temps.py  ──► SSH to each node ──► temperature sensors
        ├──► check_docker.py   ──► SSH to each node ──► Docker status
        │
        └──► topology.py (aggregator)
                  │
                  ├── REGISTRY["cluster_health"]
                  ├── REGISTRY["cluster_temps"]
                  └── REGISTRY["cluster_uptime"]
                          │
                          ▼
                   Unified telemetry dict
```

### Connection Details

| Parameter | Value |
|-----------|-------|
| SSH user (temps) | `maynard` |
| SSH user (Docker) | `SSH_USER` from `config` module |
| SSH key | `SSH_KEY_PATH` from `config` module |
| SSH options | `BatchMode=yes`, `ConnectTimeout=3` |
| Subprocess timeout | 10 seconds |
| Concurrency | `ThreadPoolExecutor(max_workers=8)` |

### Inventory Structure

All Python tools depend on `~/lab-runner/inventory.json`, which contains a `"nodes"` array. Each node entry provides:

- `ip` — node IP address for SSH
- `hostname` — display name
- `init` — init system type (`"openrc"` or systemd)
- `docker` — boolean flag indicating Docker presence

### Ansible vs. Python: When to Use Which

| Scenario | Use |
|----------|-----|
| Quick manual check from terminal | `ansible-playbook cluster-health.yml` |
| Programmatic/automated telemetry | `lab-runner` tools via `topology.py` |
| Role-aware checks (init system detection) | `cluster_health.py` |
| Temperature monitoring | `cluster_temps.py` |
| Docker container audit | `check_docker.py` |

The Ansible playbook is stateless and human-readable — ideal for ad-hoc diagnostics. The Python tools are designed for programmatic consumption, feeding into `topology.py` which can expose a consolidated cluster view. Both layers share the same underlying data (uptime, disk, services) but differ in how they discover hosts and present results.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 11:55 AM EST.*
