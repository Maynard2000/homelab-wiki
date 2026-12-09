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
| `cluster_uptime.py` | `lab-runner/tools/` | Python tool (SSH-based) |
| `audit_node.py` | `lab-runner/tools/` | Python tool (SSH-based) |
| `discover_nodes.py` | `lab-runner/tools/` | Python tool (LAN scanner) |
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

All tasks are marked `changed_when: false` — they are purely informational and never alter system state. Results are displayed via `debug` messages after each command runs.

### `cluster_health.py`

Runs a fast, read-only health check across all discovered cluster nodes listed in `inventory.json`. It connects to each node over SSH and gathers key system metrics concurrently, giving a consolidated health snapshot.

### `cluster_temps.py`

Reports CPU and GPU temperatures in Celsius across all discovered cluster nodes in `inventory.json`. Useful for spotting thermal issues before they cause throttling or hardware damage.

### `check_docker.py`

Checks the status of the Docker service and lists running containers on all cluster nodes. For example, recent output showed:

- **pihole**: Docker active, running `caddy:2-alpine`
- **orin-nano**: Docker active, running `otterwiki:2` and `qdrant:latest`
- **sandbox / ai-master / agx-orin**: Docker active, no running containers

### `cluster_uptime.py`

Reports uptime and 1-minute load average across all nodes in `inventory.json`. This is the programmatic equivalent of the Ansible uptime check but runs concurrently and returns structured data.

### `audit_node.py`

Runs a safe, read-only baseline and disk audit on a target node from `inventory.json`. It provides a deeper per-node inspection than the cluster-wide tools.

### `discover_nodes.py`

Scans the local LAN to discover SSH-accessible cluster nodes, detects their OS, init system, hardware, RAM, GPU, and Docker status, then updates `inventory.json` and `inventory.md`. This is the tool that keeps the node inventory current.

---

## 3. How It Is Deployed and Wired Together

### Data Flow

```
discover_nodes.py  ──writes──▶  inventory.json
                                      │
        ┌─────────────────────────────┤
        ▼                             ▼
  cluster_health.py            cluster-health.yml
  cluster_temps.py             (Ansible, hosts: all)
  check_docker.py
  cluster_uptime.py
        │                             │
        ▼                             ▼
   stdout / JSON              Ansible debug output
```

1. **Discovery** — `discover_nodes.py` scans the LAN via SSH probing and populates `inventory.json` with node hostnames, IPs, OS details, and hardware info.
2. **Python tools** — Each tool reads `inventory.json`, opens SSH sessions to every node, runs its specific commands concurrently, and prints structured results.
3. **Ansible playbook** — `cluster-health.yml` runs independently against the Ansible inventory (which mirrors the same nodes), executing `uptime`, `df -h`, and `free -h` with `gather_facts: yes` for additional system context.

### Key Design Points

- **Read-only by default**: Every tool and the Ansible playbook use `changed_when: false` or equivalent read-only commands. Nothing in this stack modifies node state.
- **Concurrent execution**: The Python tools use SSH-based concurrency to query all nodes in parallel, making cluster-wide checks fast even as the node count grows.
- **Inventory-driven**: All Python tools depend on `inventory.json` as their single source of truth for node addresses. Running `discover_nodes.py` refreshes this file after any topology change.
- **No systemd units or persistent services**: This stack is entirely on-demand — invoked manually or by the orchestrator when a health check is needed. There are no daemons, timers, or cron jobs involved.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 06:05 PM EST.*
