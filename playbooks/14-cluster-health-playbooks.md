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
LAN Scan → discover_nodes.py → inventory.json
                                    ↓
              ┌─────────────────────┼─────────────────────┐
              ↓                     ↓                     ↓
      cluster_health.py    cluster_temps.py       check_docker.py
      cluster_uptime.py    audit_node.py
              ↓                     ↓                     ↓
         SSH to each node → collect metrics → display results
```

### Deployment Details

- **Ansible playbook** (`cluster-health.yml`): Lives in `homelab-iac/playbooks/`. Invoked manually via `ansible-playbook cluster-health.yml`. Uses the standard Ansible inventory to target all hosts. Gathers facts (`gather_facts: yes`) before running its three diagnostic tasks.

- **Python tools** (`lab-runner/tools/`): Each tool reads `~/lab-runner/inventory.json` to determine which nodes to contact. They connect over SSH (no persistent daemons or systemd units required). Tools are invoked on-demand by the operator or by the `lab-runner` orchestrator.

- **Inventory** (`inventory.json`): The single source of truth for node discovery. Updated by `discover_nodes.py` after a LAN scan. All SSH-based tools consume this file to know which hosts to target.

### Key Design Points

- **No persistent monitoring daemons** — these are on-demand, pull-based checks rather than continuous exporters (no Prometheus node_exporter or Grafana dashboards in this stack).
- **Read-only by design** — all tools and the Ansible playbook perform zero mutations. `changed_when: false` on every Ansible task enforces this.
- **SSH-based telemetry** — no agent installation required on target nodes; standard SSH access is sufficient.
- **Concurrent execution** — the Python tools connect to multiple nodes in parallel for speed.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 05:38 AM EST.*
