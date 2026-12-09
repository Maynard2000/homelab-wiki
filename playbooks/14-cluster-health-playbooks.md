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

All tasks are marked `changed_when: false` — they are purely informational and never alter system state. Results are displayed via `debug` modules so they appear inline in the Ansible output.

### `cluster_health.py`

Runs a fast, read-only health check across all discovered cluster nodes listed in `inventory.json`. It connects to each node over SSH and gathers key system metrics concurrently.

### `cluster_temps.py`

Reports CPU and GPU temperatures in Celsius across all discovered cluster nodes in `inventory.json`. Useful for spotting thermal issues before they cause throttling or hardware damage.

### `check_docker.py`

Checks the status of the Docker service and lists running containers on all cluster nodes. Recent output from a live run shows:

- **pihole** — Docker active; running container: `caddy:2-alpine`
- **orin-nano** — Docker active; running containers: `redimp/otterwiki:2`, `qdrant/qdrant:latest`
- **sandbox** — Docker active; no running containers
- **ai-master** — Docker active; no running containers
- **agx-orin** — Docker active; no running containers
- **maynard-Z170N-Gaming-5** — Error encountered (non-zero exit status 4)
- **appliance** — Error encountered

### `cluster_uptime.py`

Reports uptime and 1-minute load average across all nodes in `inventory.json`.

### `audit_node.py`

Runs a safe, read-only baseline and disk audit on a target node from `inventory.json`.

### `discover_nodes.py`

Scans the local LAN to discover SSH-accessible cluster nodes, detects their OS, init system, hardware, RAM, GPU, and Docker status, then updates `inventory.json` and `inventory.md`.

---

## 3. How It Is Deployed and Wired Together

### Data Flow

```
discover_nodes.py  ──writes──▶  inventory.json
                                      │
                                      ▼
        cluster_health.py ◀──reads── inventory.json
        cluster_temps.py  ◀──reads── inventory.json
        cluster_uptime.py ◀──reads── inventory.json
        check_docker.py   ◀──reads── inventory.json
        audit_node.py     ◀──reads── inventory.json
```

1. **Discovery** (`discover_nodes.py`) scans the LAN, identifies reachable nodes, and writes their details into `inventory.json`.
2. **Health tools** all read from `inventory.json` to know which nodes to SSH into. They run concurrently, collecting metrics in parallel for speed.
3. **Ansible playbook** (`cluster-health.yml`) operates independently via the Ansible inventory, targeting `hosts: all` with `gather_facts: yes`.

### Key Design Points

- **Read-only by default** — every tool and playbook task is non-destructive. No service restarts, no config changes.
- **SSH-based telemetry** — the Python tools connect over SSH to each node, avoiding the need for agents installed on endpoints.
- **Inventory-driven** — `inventory.json` is the single source of truth for node addresses and metadata. Re-run `discover_nodes.py` after adding or removing hardware.
- **Recent commit** (`258626f`) updated the discovered node inventory state, keeping `inventory.json` in sync with the current cluster topology.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 11:51 AM EST.*
