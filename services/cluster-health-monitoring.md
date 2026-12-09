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

All tasks are marked `changed_when: false`—this is a read-only diagnostic, never a state-changing operation. The playbook also sets `gather_facts: yes`, so Ansible collects OS and hardware facts before running the commands, which can enrich future conditional logic.

### Python Tools (lab-runner)

These tools live in `lab-runner/tools/` and are registered in the lab-runner tool registry. They read node addresses from `inventory.json` and execute commands over SSH, typically with concurrency for speed.

- **`cluster_health`** — Runs a fast, read-only health check across all discovered cluster nodes in `inventory.json`. This is the primary "how is the cluster doing right now?" tool.
- **`cluster_temps`** — Reports CPU and GPU temperatures in Celsius across all discovered cluster nodes. Useful for spotting thermal throttling or failing fans.
- **`cluster_uptime`** — Reports uptime and 1-minute load average across all nodes in `inventory.json`. Complements the Ansible uptime check with load data.
- **`check_docker`** — Checks the status of the Docker service and lists running containers on all cluster nodes. Essential for verifying that containerized workloads are alive.
- **`audit_node`** — Runs a safe read-only baseline and disk audit on a single target node from `inventory.json`. More granular than the cluster-wide tools; useful for deep-diving into one machine.

### Supporting Components

- **`topology.py`** — Aggregates node topology information, providing a structured view of which nodes exist and how they relate.
- **`inventory.json`** — The single source of truth for node addresses, roles, and metadata. All Python health tools read from this file. It is updated by the `discover_nodes` tool, which scans the local LAN to discover SSH-accessible cluster nodes, detect their OS, init system, hardware, RAM, GPU, and Docker status, then writes results back to `inventory.json` and `inventory.md`.

---

## 3. How It Is Deployed and Wired Together

### Deployment Model

Everything is **on-demand**. There are no systemd timers, cron jobs, or persistent monitoring daemons in the current codebase. The operator triggers health checks in two ways:

1. **Via lab-runner tool registry** — The Python tools (`cluster_health`, `cluster_temps`, `check_docker`, `cluster_uptime`, `audit_node`) are invoked through the lab-runner interface. Each tool reads `inventory.json` to get the list of target nodes, then SSHes into them concurrently.
2. **Via Ansible** — The `cluster-health.yml` playbook is run manually with `ansible-playbook`, targeting all hosts defined in the Ansible inventory.

### Data Flow

```
inventory.json  ──→  Python tools  ──→  SSH to each node  ──→  results
Ansible inventory  ──→  cluster-health.yml  ──→  SSH to each host  ──→  stdout
```

- The Python tools pull node lists from `inventory.json` (maintained by `discover_nodes`).
- The Ansible playbook uses its own inventory (defined in `homelab-iac`).
- Both paths are read-only and produce text output—no databases, no alerting integrations, no persistent state.

### Key Design Points

- **Read-only by design**: Every check is diagnostic. No tool or playbook modifies system state.
- **Concurrency**: The Python tools use concurrent SSH execution to check all nodes in parallel, keeping sweep times low even as the cluster grows.
- **Inventory-driven**: `inventory.json` is the canonical node list. The `discover_nodes` tool can repopulate it by scanning the LAN, ensuring the health tools always have an up-to-date target list.
- **Complementary coverage**: The Ansible playbook provides a quick manual sweep; the Python tools offer richer, role-aware checks (temperatures, Docker status, load averages) that go beyond the basic uptime/disk/memory trio.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 02:24 AM EST.*
