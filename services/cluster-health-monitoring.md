# Cluster Health & Monitoring

## Overview

The homelab maintains cluster health through two complementary layers: an **Ansible playbook** for ad-hoc, on-demand health sweeps across all nodes, and a **Python-based tool suite** inside `lab-runner` that provides programmatic, role-aware health checks with concurrent SSH execution. Together they give the operator a fast, reliable picture of uptime, disk, memory, temperatures, failed services, and Docker container status across every machine in the cluster.

---

## 1. What Is Installed / Configured

| Layer | Artifact | Location |
|-------|----------|----------|
| Ansible | `cluster-health.yml` playbook | `homelab-iac/playbooks/` |
| Python tool | `cluster_health.py` | `lab-runner/tools/` |
| Python tool | `cluster_temps.py` | `lab-runner/tools/` |
| Python tool | `check_docker.py` | `lab-runner/tools/` |
| Python tool | `cluster_uptime.py` | `lab-runner/tools/` |
| Python tool | `audit_node.py` | `lab-runner/tools/` |
| Topology aggregator | `topology.py` | `lab-runner/` |
| Inventory | `inventory.json` | `~/lab-runner/inventory.json` |

No dedicated systemd service or cron job is referenced in the current codebase for periodic execution—these tools are invoked on demand through the lab-runner tool registry or manually via `ansible-playbook`.

---

## 2. What Each Component Does

### Ansible Playbook — `cluster-health.yml`

A straightforward diagnostic playbook that runs against **all hosts** in the Ansible inventory. It performs three checks and prints results:

| Task | Command | Purpose |
|------|---------|---------|
| System uptime | `uptime` | Confirms nodes are up and shows how long |
| Disk usage | `df -h` | Flags full or nearly-full filesystems |
| Memory usage | `free -h` | Detects memory pressure or swap thrashing |

Each task registers its output and uses `debug` to display it. The playbook sets `changed_when: false` on all tasks (they are read-only) and `gather_facts: yes` to collect OS-level facts before running.

### Python Tools — `lab-runner/tools/`

These tools are registered in the lab-runner tool registry and invoked programmatically (e.g., by the orchestrator or on operator request). They all read node targets from `inventory.json`.

- **`cluster_health`** — Runs a fast, read-only health check across all discovered cluster nodes. Covers uptime, disk, memory, temperatures, failed systemd services, and Docker container status in a single pass.
- **`cluster_uptime`** — Reports uptime and 1-minute load average across all nodes. Lightweight and useful for a quick "is everything alive?" check.
- **`cluster_temps`** — Reports CPU and GPU temperatures in Celsius across all discovered nodes. Essential for catching thermal issues on compact hardware like the Orin Nano and AGX Orin.
- **`check_docker`** — Checks the status of the Docker service and lists running containers on all cluster nodes. Recent runs confirmed Docker active on `pihole` (running `caddy:2-alpine`), `orin-nano` (running `otterwiki:2` and `qdrant:latest`), `sandbox`, `ai-master`, and `agx-orin`. Errors were encountered on `maynard-Z170N-Gaming-5` and `appliance` (non-zero exit status).
- **`audit_node`** — Runs a safe, read-only baseline and disk audit on a single target node from inventory. Useful for deep-diving one machine without touching the rest of the cluster.

### Supporting Infrastructure

- **`topology.py`** — Aggregates node topology data (roles, connections, hardware) from inventory into a structured view used by other tools and the orchestrator.
- **`inventory.json`** — The single source of truth for node addresses, roles, and metadata. All Python health tools read from this file to determine which nodes to check.
- **`discover_nodes`** — A companion tool that scans the local LAN to discover SSH-accessible cluster nodes, detect their OS, init system, hardware, RAM, GPU, and Docker status, then updates `inventory.json` and `inventory.md`.

---

## 3. How It Is Deployed and Wired Together

### Deployment Model

Everything is **on-demand**—no systemd timers, no cron jobs, no continuous monitoring daemon. The operator triggers health checks through two paths:

1. **Ansible path:** Run `ansible-playbook cluster-health.yml` from the control node. This SSHes into every host in the Ansible inventory, executes the three diagnostic commands, and prints results to stdout.

2. **Lab-runner path:** The Python tools are registered in the lab-runner tool registry. The orchestrator can invoke them programmatically (e.g., during a conversation or automated workflow), or the operator can call them directly. Each tool opens concurrent SSH sessions to the nodes listed in `inventory.json`, runs the relevant commands, and returns structured output.

### Data Flow

```
inventory.json ──► Python tools ──► SSH to nodes ──► command output
       │                                              │
       ▼                                              ▼
  topology.py ◄── node metadata              operator / orchestrator
```

- `inventory.json` is the starting point. It contains node hostnames, IP addresses, roles, and hardware details.
- Python tools read inventory, fan out SSH connections concurrently, and collect command results.
- Results are returned as structured text to the caller (orchestrator or operator).
- `discover_nodes` can refresh `inventory.json` by scanning the LAN, keeping the node list current without manual edits.

### Key Design Points

- **Read-only by design.** Every health check uses non-mutating commands (`uptime`, `df`, `free`, `systemctl status`, `docker ps`). No tool modifies node state.
- **No persistent monitoring.** This is a point-in-time diagnostic system, not a continuous metrics pipeline. For historical trending, you would need to add a separate solution (e.g., Prometheus + Grafana), which is not currently deployed.
- **Docker status varies by node.** Not all nodes run Docker or have containers. The `check_docker` tool handles nodes where Docker is inactive or returns errors gracefully, reporting the failure rather than crashing.
- **Recent codebase changes** (commits `1a069cb`, `385dee7`) added dynamic LLM node management and mode-aware routing to the orchestrator, but these changes do not alter the health-check tooling itself—the tools remain focused on infrastructure diagnostics.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 09:43 PM EST.*
