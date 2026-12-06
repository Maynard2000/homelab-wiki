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

Collects **temperature sensor readings** from every node via SSH. It connects as `maynard@<ip>` with a 3-second connect timeout and a 10-second overall timeout. If no sensor data is returned, it reports `"no sensor data"`. Like `cluster_health.py`, it uses a `ThreadPoolExecutor` (max 8 workers) for parallel execution and reads the node list from `inventory.json`.

### `check_docker.py` (Python Tool)

Checks the **Docker service status** and lists running containers on all cluster nodes. It SSHes into each node using credentials from a shared `config` module (`SSH_USER`, `SSH_KEY_PATH`) and runs `systemctl is-active docker` to verify the daemon is running. It also reads from `inventory.json` and uses `ThreadPoolExecutor` for concurrency.

### `topology.py` (Telemetry Aggregator)

The **top-level orchestrator** that pulls results from multiple registered tools and merges them into a unified telemetry dictionary:

| Tool Called | Output Parsed Into |
|-------------|--------------------|
| `cluster_health` | `health_map` (via `parse_sections`) |
| `cluster_temps` | `temps_map` (via `parse_sections`) |
| `cluster_uptime` | `uptime_map` (split on `:` delimiter) |

This gives a single consolidated view of cluster state — the data source for any dashboard or alerting layer built on top.

---

## 3. How It Is Deployed and Wired Together

### Data Flow

```
inventory.json
      │
      ├──► cluster_health.py ──┐
      ├──► cluster_temps.py ───┤
      ├──► check_docker.py ────┤
      │                        ▼
      │                  topology.py
      │                        │
      │                        ▼
      │               Unified telemetry dict
      │
      └──► cluster-health.yml (Ansible, independent path)
```

### Connectivity & Authentication

| Method | Auth | Used By |
|--------|------|---------|
| SSH (`BatchMode=yes`, `ConnectTimeout=3`) | Key-based (`SSH_KEY_PATH`) | `check_docker.py` |
| SSH (`BatchMode=yes`, `ConnectTimeout=3`) | User `maynard` | `cluster_temps.py` |
| SSH (implicit via `check_one`) | Per-node config | `cluster_health.py` |
| Ansible SSH | Standard Ansible inventory config | `cluster-health.yml` |

### Concurrency Model

All Python tools use `concurrent.futures.ThreadPoolExecutor` to fan out SSH checks across nodes simultaneously. `cluster_temps.py` caps at 8 workers; the others use defaults. This keeps total check time bounded even as the cluster grows.

### Tool Registry Pattern

Each Python tool exposes a `TOOL_NAME`, `TOOL_DESC`, and a `run(**kwargs)` function. These are registered in a central `REGISTRY` dictionary inside `lab-runner`. `topology.py` calls them by key (`REGISTRY["cluster_health"]["fn"]()`), making the system extensible — adding a new health tool only requires registering it and adding a parse step in `topology.py`.

### Ansible vs. Python: When to Use Which

| Scenario | Use |
|----------|-----|
| Quick manual check from terminal | `ansible-playbook cluster-health.yml` |
| Programmatic / automated telemetry | `lab-runner` tools via `topology.py` |
| Role-aware checks (init system detection) | `cluster_health.py` |
| Temperature monitoring | `cluster_temps.py` |
| Docker container audit | `check_docker.py` |

The Ansible playbook is stateless and human-readable; the Python suite is designed for repeated programmatic invocation and aggregation.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 15:23 UTC.*
