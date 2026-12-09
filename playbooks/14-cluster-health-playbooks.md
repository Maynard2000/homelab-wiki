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

Runs a fast, read-only health check across all discovered cluster nodes listed in `inventory.json`. It connects to each node over SSH and collects key system metrics concurrently, giving a consolidated health snapshot.

### `cluster_temps.py`

Reports CPU and GPU temperatures in Celsius across all discovered cluster nodes in `inventory.json`. Useful for spotting thermal issues before they cause throttling or hardware damage.

### `check_docker.py`

Checks the status of the Docker service and lists running containers on all cluster nodes. For example, recent output showed:

- **pihole**: Docker active, running `caddy:2-alpine`
- **orin-nano**: Docker active, running `otterwiki:2` and `qdrant/qdrant:latest`
- **sandbox / ai-master / agx-orin**: Docker active, no running containers

### `cluster_uptime.py`

Reports uptime and 1-minute load average across all nodes in `inventory.json`. This is the programmatic equivalent of the Ansible uptime check, but aggregated across the cluster.

### `audit_node.py`

Runs a safe, read-only baseline and disk audit on a single target node from `inventory.json`. Use this for deep-diving into one specific machine.

### `discover_nodes.py`

Scans the local LAN to discover SSH-accessible cluster nodes, detects their OS, init system, hardware, RAM, GPU, and Docker status, then updates `inventory.json` and `inventory.md`. This is the tool that keeps the node inventory current.

---

## 3. How It Is Deployed and Wired Together

### Data Flow

```
LAN Scan (discover_nodes.py)
        │
        ▼
  inventory.json  ◄── source of truth for all tools
        │
        ├──► cluster_health.py   (SSH → all nodes)
        ├──► cluster_uptime.py   (SSH → all nodes)
        ├──► cluster_temps.py    (SSH → all nodes)
        ├──► check_docker.py     (SSH → all nodes)
        └──► audit_node.py       (SSH → single node)
```

### Ansible Path

The `cluster-health.yml` playbook lives in `homelab-iac/playbooks/` and uses the standard Ansible inventory. It runs with `gather_facts: yes` and targets `hosts: all`, meaning every node defined in the Ansible inventory receives the uptime, disk, and memory checks. It is invoked manually via:

```bash
ansible-playbook -i <inventory> cluster-health.yml
```

### Python Tool Path

The `lab-runner` tools are invoked programmatically (by the orchestrator or manually). They all read from `~/lab-runner/inventory.json` to determine which nodes to contact. Each tool opens SSH connections to the target nodes, runs the relevant commands, and returns structured output. The `discover_nodes.py` tool is the bootstrap — it populates the inventory that all other tools depend on.

### Key Design Points

- **Read-only by default**: Every tool and the Ansible playbook are purely diagnostic. No configuration changes, no restarts, no writes.
- **Inventory-driven**: All Python tools share `inventory.json` as their node source. Running `discover_nodes.py` refreshes it automatically.
- **Concurrent execution**: The Python tools connect to multiple nodes in parallel, making cluster-wide checks fast even as the node count grows.
- **Complementary coverage**: Ansible provides a quick manual check using standard commands; the Python suite adds temperature monitoring, Docker status, and per-node deep audits that go beyond what the playbook covers.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 08:44 AM EST.*
