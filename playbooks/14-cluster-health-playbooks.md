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

Reads the same `inventory.json` and SSHes into each node to collect temperature sensor data. It uses a `ThreadPoolExecutor` with a maximum of **8 workers** for concurrency. Each SSH connection uses `BatchMode=yes` and a `ConnectTimeout=3` seconds, with an overall subprocess timeout of **10 seconds**. If a node returns no sensor data, the tool reports `"no sensor data"` rather than failing. The SSH user is `maynard`.

### `check_docker.py` (Python Tool)

Checks the **Docker service status** and lists running containers on all cluster nodes. It reads `inventory.json`, then for each node:

1. Runs `systemctl is-active docker` via SSH to confirm the Docker daemon is running.
2. Imports `SSH_USER` and `SSH_KEY_PATH` from a shared `config` module, using explicit key-based authentication (`-i {SSH_KEY_PATH}`).

Like the other tools, it uses `ThreadPoolExecutor` for parallel execution across nodes.

### `topology.py` (Telemetry Aggregator)

The **top-level collector** that pulls results from multiple registered tools and merges them into a unified telemetry dictionary. It calls:

| Tool | Registry Key | Output |
|------|-------------|--------|
| `cluster_health` | `REGISTRY["cluster_health"]` | Failed services + disk usage per node |
| `cluster_temps` | `REGISTRY["cluster_temps"]` | Temperature readings per node |
| `cluster_uptime` | `REGISTRY["cluster_uptime"]` | Uptime values per node |

It uses a `parse_sections()` helper to break the raw multi-node output into per-host maps, then builds a consolidated `health_map`, `temps_map`, and `uptime_map`. This is the data source for any dashboard or alerting layer built on top of `lab-runner`.

---

## 3. How It Is Deployed and Wired Together

### Inventory: The Single Source of Truth

All Python tools depend on `~/lab-runner/inventory.json`. This file contains a `"nodes"` array where each entry carries:

| Field | Purpose |
|-------|---------|
| `ip` | Node IP address for SSH |
| `hostname` | Human-readable node name |
| `init` | Init system (`openrc` or `systemd`) |
| `docker` | Boolean — whether Docker is expected on this node |

The Ansible playbook does **not** use this JSON file; it relies on the standard Ansible inventory instead. The two systems are independent but cover the same nodes.

### SSH Wiring

All Python tools connect to nodes via SSH with consistent hardening:

- **`BatchMode=yes`** — no interactive prompts; fails fast if auth is missing.
- **`ConnectTimeout=3`** — 3-second connection timeout to avoid hanging on unreachable nodes.
- **Key-based auth** — `check_docker.py` explicitly passes `-i {SSH_KEY_PATH}` from the shared `config` module. `cluster_temps.py` connects as `maynard@{ip}`.

### Concurrency Model

Every Python tool uses `concurrent.futures` (either `ThreadPoolExecutor` or `concurrent.futures` directly) to check nodes in parallel rather than sequentially. `cluster_temps.py` caps workers at 8. This keeps total check time bounded even as the cluster grows.

### Tool Registry Pattern

Each Python tool exports a `TOOL_NAME`, `TOOL_DESC`, and a `run()` function. These are registered in a central `REGISTRY` dictionary inside `lab-runner`. The aggregator (`topology.py`) calls tools by registry key, making it trivial to add new health checks — drop a new tool file into `lab-runner/tools/`, register it, and `topology.py` can pull it in.

### Data Flow Summary

```
inventory.json
      │
      ├──► cluster_health.py ──► failed services + disk usage
      ├──► cluster_temps.py  ──► temperature sensors
      ├──► check_docker.py   ──► Docker status + containers
      │
      ▼
  topology.py (aggregator)
      │
      ▼
  Unified telemetry dict (health_map, temps_map, uptime_map)
```

The Ansible playbook (`cluster-health.yml`) sits outside this flow entirely — it is invoked manually via `ansible-playbook` for quick terminal checks, while the Python toolchain provides the programmatic, parallel, registry-driven path used by `topology.py` and any downstream consumers.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 10:45 PM EST.*
