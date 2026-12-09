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

Each task registers its output and uses a `debug` task to display it. The playbook sets `gather_facts: yes` and `changed_when: false` on all commands (they are read-only).

### Python Tools (lab-runner)

These tools are registered in the lab-runner tool registry and invoked programmatically:

- **`cluster_health`** — Runs a fast, read-only health check across all discovered cluster nodes listed in `inventory.json`.
- **`cluster_temps`** — Reports CPU and GPU temperatures in Celsius across all discovered nodes.
- **`cluster_uptime`** — Reports uptime and 1-minute load average across all nodes.
- **`check_docker`** — Checks the status of the Docker service and lists running containers on all cluster nodes.
- **`audit_node`** — Runs a safe read-only baseline and disk audit on a single target node from `inventory.json`.

### Node Discovery

The **`discover_nodes`** tool scans the local LAN to discover SSH-accessible cluster nodes, detects their OS, init system, hardware, RAM, GPU, and Docker status, and updates `inventory.json` and `inventory.md`. This keeps the inventory current as nodes are added or removed.

---

## 3. How It Is Wired Together

### Data Flow

1. **Inventory source** — `inventory.json` is the single source of truth for node addresses, roles, and metadata. It is populated and maintained by `discover_nodes`.
2. **Ansible path** — `cluster-health.yml` targets `hosts: all` from the Ansible inventory, SSHes into each node, runs the three diagnostic commands, and prints results to stdout.
3. **Python tool path** — Each Python tool reads `inventory.json`, opens concurrent SSH sessions to each node, runs the relevant commands, and returns structured results to the lab-runner orchestrator.

### Known Cluster Nodes (from recent `check_docker` output)

| Node | Docker Status |
|------|---------------|
| `pihole` | Active — running `caddy:2-alpine` |
| `sandbox` | Active — no containers |
| `ai-master` | Active — no containers |
| `orin-nano` | Active — running `otterwiki:2`, `qdrant:latest` |
| `agx-orin` | Active — no containers |
| `maynard-Z170N-Gaming-5` | Error (exit status 4) |
| `appliance` | Error encountered |

### Execution Model

- **No persistent daemon** — All tools are on-demand. They are triggered by the operator or by the lab-runner orchestrator during a conversation.
- **No cron or systemd timer** — Periodic automated sweeps are not configured in the current codebase.
- **Read-only by design** — Every tool and the Ansible playbook use only read commands (`uptime`, `df`, `free`, `systemctl status`, `docker ps`). No state is mutated on target nodes.

### Recent Changes

Recent commits have focused on orchestrator improvements (4-zone KV cache architecture, thread lifecycle, context-aware tool gating) and harness reliability (capping consecutive tool parse/lint errors at 2 retries, defensive JSON/Markdown parsing). The node inventory state was also updated, reflecting ongoing discovery activity.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 05:57 PM EST.*
