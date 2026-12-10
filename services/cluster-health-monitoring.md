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

Each task registers its output and uses `debug` to print it. The playbook sets `gather_facts: yes` so Ansible collects OS and hardware facts before running the checks. All tasks are marked `changed_when: false` since they are purely read-only.

### Python Tools (lab-runner)

These tools are registered in the lab-runner tool registry and invoked programmatically. They read node topology from `inventory.json` and execute commands over SSH, often concurrently.

- **`cluster_health`** — Runs a fast, read-only health check across all discovered cluster nodes. Covers uptime, disk, memory, temperatures, failed services, and Docker status in a single pass.
- **`cluster_uptime`** — Reports uptime and 1-minute load average across all nodes. Useful for a quick "is everything alive?" check.
- **`cluster_temps`** — Reports CPU and GPU temperatures in Celsius across all nodes. Critical for spotting thermal throttling on compact hardware like the Orin Nano and AGX Orin.
- **`check_docker`** — Checks the status of the Docker service and lists running containers on all cluster nodes. Recent runs have shown Docker active on most nodes; some nodes (e.g., `maynard-Z170N-Gaming-5`, `appliance`) have returned non-zero exit codes indicating Docker issues.
- **`audit_node`** — Runs a safe, read-only baseline and disk audit on a single target node from `inventory.json`. More detailed than the cluster-wide checks—useful for deep-diving into one machine.

### Supporting Tools

- **`discover_nodes`** — Scans the local LAN to discover SSH-accessible cluster nodes, detects their OS, init system, hardware, RAM, GPU, and Docker status, then updates `inventory.json` and `inventory.md`. This is how the inventory stays current.
- **`topology.py`** — Aggregates node information into a topology view used by other tools.

---

## 3. How It Is Deployed and Wired Together

### Inventory as the Single Source of Truth

All Python tools read from `~/lab-runner/inventory.json`, which is populated and maintained by `discover_nodes`. The Ansible playbook uses `homelab-iac/inventory.ini` as its inventory source. Both inventories describe the same cluster nodes but serve different toolchains.

### Execution Flow

1. **On-demand invocation**: The operator (or the AI assistant) calls a tool by name through the lab-runner tool registry. The tool reads `inventory.json`, fans out SSH connections to each node, runs the relevant commands, and returns structured results.
2. **Ansible path**: The operator runs `ansible-playbook cluster-health.yml` manually. Ansible reads `inventory.ini`, connects to all hosts, runs the three diagnostic commands, and prints results to stdout.
3. **No scheduled execution**: Neither layer runs on a timer. There is no cron job or systemd timer wired to these health checks in the current codebase.

### Recent Changes

- **`pi4-worker-01` renamed to `worker-01`** in telemetry metadata, triage, and inventory (commit `da25942`). Any references to the old hostname in monitoring output or inventory files should be updated.
- **180-second background hang-watchdog** wired into task heartbeats and the ticket engine (commit `5bd72a6`), providing a safety net for long-running health checks that might stall.
- **`reset_sandbox` tool** added with a mutating-tools confirmation gate and verified against `homelab-iac/inventory.ini` by checking boot timestamp changes (commits `e79e263`, `3aa41d3`, `e6c5a74`). This is a remediation tool rather than a monitoring tool, but it integrates with the same inventory.

### Key Nodes and Docker Status

From recent `check_docker` runs:

- **`pihole`** — Docker active, running `caddy:2-alpine`
- **`orin-nano`** — Docker active, running `otterwiki:2` and `qdrant:latest`
- **`sandbox`** — Docker active, no running containers
- **`ai-master`** — Docker active, no running containers
- **`agx-orin`** — Docker active, no running containers
- **`maynard-Z170N-Gaming-5`** — Error (exit status 4)
- **`appliance`** — Error (non-zero exit)

The error nodes warrant investigation—Docker may not be installed, the service may be stopped, or SSH access may be restricted.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 02:11 PM EST.*
