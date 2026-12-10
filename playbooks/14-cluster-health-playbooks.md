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

All tasks are marked `changed_when: false` — they are purely informational and never alter system state. Results are displayed via `debug` messages after each command registers its output.

### `cluster_health.py`

Runs a fast, read-only health check across all discovered cluster nodes listed in `inventory.json`. It connects to each node over SSH and gathers key vitals in a single pass.

### `cluster_temps.py`

Reports CPU and GPU temperatures in Celsius across all discovered cluster nodes in `inventory.json`. Useful for spotting thermal throttling or failing fans before they cause outages.

### `check_docker.py`

Checks the status of the Docker service and lists running containers on all cluster nodes. For example, it can confirm that `pihole` is running a `caddy:2-alpine` container, or that `orin-nano` is hosting `otterwiki` and `qdrant`.

### `cluster_uptime.py`

Reports uptime and 1-minute load average across all nodes in `inventory.json`. This gives a quick snapshot of which nodes are freshly rebooted versus long-running, and whether any node is under heavy load.

### `audit_node.py`

Runs a safe, read-only baseline and disk audit on a target node from `inventory.json`. It provides a deeper per-node inspection compared to the cluster-wide tools.

### `discover_nodes.py`

Scans the local LAN to discover SSH-accessible cluster nodes, detects their OS, init system, hardware, RAM, GPU, and Docker status, then updates `inventory.json` and `inventory.md`. This is the tool that keeps the node inventory current when new hardware is added.

---

## 3. How It Is Deployed and Wired Together

### Data Flow

```
inventory.json  ←  discover_nodes.py (LAN scan)
       │
       ├──→ cluster_health.py   (SSH → all nodes)
       ├──→ cluster_temps.py    (SSH → all nodes)
       ├──→ check_docker.py     (SSH → all nodes)
       ├──→ cluster_uptime.py   (SSH → all nodes)
       └──→ audit_node.py       (SSH → single node)

Ansible Inventory  ←→  cluster-health.yml  (SSH → all hosts)
```

### Key Details

- **`inventory.json`** is the single source of truth for the Python tool suite. Every tool reads it to determine which nodes to contact. Running `discover_nodes.py` refreshes it automatically.
- **The Ansible playbook** uses the standard Ansible inventory (hosts file), which is maintained separately from `inventory.json`. Both ultimately target the same physical nodes.
- **All tools are read-only.** None of them modify system state — they gather telemetry and display results.
- **SSH is the transport layer.** Each Python tool opens SSH connections to nodes and executes commands remotely, collecting stdout for parsing.
- **Recent orchestrator improvements** (commit `350d283`) added a 4-zone KV cache architecture and thread lifecycle management, which can improve concurrent tool execution when multiple health checks run in parallel.
- **Error resilience** (commit `44e802c`) caps consecutive tool parse/lint errors at 2 retries, preventing runaway loops when a node is unreachable or returns unexpected output.

### Typical Workflow

1. **New hardware arrives** → run `discover_nodes.py` to scan the LAN and populate `inventory.json`.
2. **Routine health check** → run `cluster_health.py` for a quick all-nodes snapshot, or `cluster-health.yml` via Ansible for the same data in playbook form.
3. **Thermal investigation** → run `cluster_temps.py` to check CPU/GPU temperatures across the fleet.
4. **Docker audit** → run `check_docker.py` to verify container status on every node.
5. **Deep-dive on one node** → run `audit_node.py` for a targeted baseline and disk audit.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 09:51 PM EST.*
