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

All tasks are marked `changed_when: false` — they are purely informational and never alter system state. Results are displayed via `debug` modules after each command runs.

### `cluster_health.py`

Runs a fast, read-only health check across all discovered cluster nodes listed in `inventory.json`. It connects to each node over SSH and collects key system metrics concurrently.

### `cluster_temps.py`

Reports CPU and GPU temperatures in Celsius across all discovered cluster nodes in `inventory.json`. Useful for spotting thermal issues before they cause throttling or hardware damage.

### `check_docker.py`

Checks the status of the Docker service and lists running containers on all cluster nodes. For example, recent output showed:

- **pihole**: Docker active, running `caddy:2-alpine`
- **orin-nano**: Docker active, running `otterwiki:2` and `qdrant:latest`
- **sandbox / ai-master / agx-orin**: Docker active, no running containers
- **maynard-Z170N-Gaming-5 / appliance**: Errors encountered (non-zero exit)

### `cluster_uptime.py`

Reports uptime and 1-minute load average across all nodes in `inventory.json`.

### `audit_node.py`

Runs a safe, read-only baseline and disk audit on a single target node from `inventory.json`.

### `discover_nodes.py`

Scans the local LAN to discover SSH-accessible cluster nodes, detects their OS, init system, hardware, RAM, GPU, and Docker status, then updates `inventory.json` and `inventory.md`.

---

## 3. How It Is Deployed and Wired Together

### Data Flow

```
LAN Scan → discover_nodes.py → inventory.json
                                    ↓
              ┌─────────────────────┼─────────────────────┐
              ↓                     ↓                     ↓
     cluster_health.py    cluster_temps.py       check_docker.py
     cluster_uptime.py    audit_node.py
              ↓                     ↓                     ↓
         SSH to each node → collect metrics → display results
```

### Ansible Layer

- **Invocation**: `ansible-playbook cluster-health.yml`
- **Target**: `hosts: all` (every node in the Ansible inventory)
- **Facts**: `gather_facts: yes` collects OS/hardware info before tasks run
- **Transport**: SSH (standard Ansible connection)
- **Output**: Debug messages printed to stdout per host

### Python Tool Layer

- **Inventory source**: `~/lab-runner/inventory.json` — a JSON file maintained by `discover_nodes.py`
- **Connection method**: SSH to each node listed in the inventory
- **Execution model**: Tools run concurrently across nodes for speed
- **Safety**: All tools are read-only; no state changes are made
- **Error handling**: Non-zero exit codes are reported per-node (e.g., unreachable or misconfigured nodes surface as errors rather than silent failures)

### Node Inventory

The inventory is the single source of truth for which nodes exist. `discover_nodes.py` populates it by scanning the LAN; all other tools consume it. Recent commits show the inventory state is periodically updated as nodes join or leave the network.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 02:57 PM EST.*
