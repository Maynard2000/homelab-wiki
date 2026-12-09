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

Each task registers its output and uses `debug` to print it. The playbook sets `gather_facts: yes` so Ansible collects OS and hardware facts before running the checks. All tasks use `changed_when: false` since they are purely read-only.

### Python Tool Suite (lab-runner)

These tools are registered in the lab-runner tool registry and can be invoked conversationally or programmatically. They all read node targets from `inventory.json`.

- **`cluster_health`** — Runs a fast, read-only health check across all discovered cluster nodes. Covers uptime, disk, memory, temperatures, failed systemd services, and Docker container status in a single pass.

- **`cluster_uptime`** — Reports uptime and 1-minute load average across all nodes. Useful for a quick "is everything alive and not overloaded?" check.

- **`cluster_temps`** — Reports CPU and GPU temperatures in Celsius across all discovered nodes. Critical for spotting thermal issues on compact hardware like the Orin Nano and AGX Orin.

- **`check_docker`** — Checks the status of the Docker service and lists running containers on all cluster nodes. Recent runs have shown Docker active on `pihole`, `sandbox`, `ai-master`, `orin-nano`, and `agx-orin`, with some nodes (e.g., `maynard-Z170N-Gaming-5`, `appliance`) returning non-zero exit codes indicating Docker may not be installed or running.

- **`audit_node`** — Runs a safe, read-only baseline and disk audit on a single target node from `inventory.json`. More detailed than the cluster-wide checks—useful for deep-diving into one machine.

### Supporting Tools

- **`discover_nodes`** — Scans the local LAN to discover SSH-accessible cluster nodes, detects their OS, init system, hardware, RAM, GPU, and Docker status, then updates `inventory.json` and `inventory.md`. This is how the node inventory is built and kept current.

- **`topology.py`** — Aggregates node data into a topology view, giving a structural overview of how nodes relate to each other.

---

## 3. How It Is Deployed and Wired Together

### Execution Flow

```
Operator / Conversational Agent
        │
        ▼
  lab-runner tool registry
        │
        ├──► cluster_health.py ──► SSH to all nodes in inventory.json
        ├──► cluster_uptime.py ──► SSH to all nodes
        ├──► cluster_temps.py  ──► SSH to all nodes
        ├──► check_docker.py   ──► SSH to all nodes
        └──► audit_node.py     ──► SSH to single target node
```

All Python tools use **concurrent SSH execution** to query nodes in parallel, keeping wall-clock time low even as the cluster grows. They read node hostnames, IPs, and credentials from `~/lab-runner/inventory.json`, which is maintained by the `discover_nodes` tool.

### Ansible Path

The `cluster-health.yml` playbook is invoked manually:

```bash
ansible-playbook homelab-iac/playbooks/cluster-health.yml
```

It targets `hosts: all` from the Ansible inventory, runs the three diagnostic commands over SSH, and prints results to stdout. This is useful when you want results outside the lab-runner context or need Ansible's fact-gathering for deeper diagnostics.

### Data Flow Summary

| Source | Feeds Into | Purpose |
|--------|-----------|---------|
| `discover_nodes` | `inventory.json` | Populates node list |
| `inventory.json` | All Python tools | Provides SSH targets |
| `topology.py` | Topology views | Structural overview |

### Known Node Docker Status (Recent Check)

From the latest `check_docker` run:

- **`pihole`** — Docker active; running `caddy:2-alpine`
- **`orin-nano`** — Docker active; running `otterwiki:2`, `qdrant:latest`
- **`sandbox`** — Docker active; no containers
- **`ai-master`** — Docker active; no containers
- **`agx-orin`** — Docker active; no containers
- **`maynard-Z170N-Gaming-5`** — Error (exit status 4)
- **`appliance`** — Error encountered

---

## Key Takeaways

- **No automated scheduling** — all health checks are on-demand, not cron-driven.
- **Two paths, same goal** — Ansible for manual sweeps, Python tools for programmatic/conversational use.
- **Inventory-driven** — `inventory.json` is the single source of truth for which nodes to check; keep it fresh with `discover_nodes`.
- **Read-only by design** — every tool and playbook task is non-mutating, safe to run at any time.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 02:49 PM EST.*
