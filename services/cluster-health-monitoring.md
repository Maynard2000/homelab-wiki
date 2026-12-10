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

Each task registers its output and displays it via `debug`, producing a consolidated report in the Ansible console. The playbook uses `gather_facts: yes` so that OS-level variables are available if needed for conditional logic.

### Python Tools (lab-runner)

These tools live in `lab-runner/tools/` and are registered in the lab-runner tool registry. They read node topology from `inventory.json` and execute checks concurrently over SSH.

- **`cluster_health`** — Runs a fast, read-only health check across all discovered cluster nodes. Covers uptime, disk, memory, temperatures, failed systemd services, and Docker status in a single pass.
- **`cluster_uptime`** — Reports uptime and 1-minute load average across all nodes in `inventory.json`.
- **`cluster_temps`** — Reports CPU and GPU temperatures in Celsius across all discovered cluster nodes.
- **`check_docker`** — Checks the status of the Docker service and lists running containers on all cluster nodes.
- **`audit_node`** — Runs a safe, read-only baseline and disk audit on a single target node from `inventory.json`.

### Supporting Tools

- **`discover_nodes`** — Scans the local LAN to discover SSH-accessible cluster nodes, detects their OS, init system, hardware, RAM, GPU, and Docker status, and updates `inventory.json` and `inventory.md`. This is how the inventory stays current when hardware changes.
- **`topology.py`** — Aggregates node topology data for the lab-runner's internal graph.

---

## 3. How It Is Deployed and Wired Together

### Inventory as the Single Source of Truth

All Python health tools read from `~/lab-runner/inventory.json`, which is maintained by the `discover_nodes` tool. The Ansible playbook uses the standard `homelab-iac` `inventory.ini` file. Both inventories describe the same physical cluster but serve different execution engines.

### Execution Flow

1. **On-demand invocation** — The operator (or the AI assistant) calls a tool by name through the lab-runner tool registry. The tool reads `inventory.json`, fans out SSH connections concurrently, collects results, and returns a structured summary.
2. **Ansible sweep** — Running `ansible-playbook cluster-health.yml` targets all hosts defined in `inventory.ini`, executes the three diagnostic commands, and prints a consolidated report.

### Recent Changes

- **`pi4-worker-01` renamed to `worker-01`** — Telemetry metadata, triage logic, and inventory files have been updated to reflect the new hostname. Any references to the old name are stale.
- **`reset_sandbox` tool added** — A verified tool for immutable overlayroot resets now exists in the mutating tools set, gated behind a confirmation fence. This is relevant to sandbox node recovery but does not alter the read-only health monitoring stack.
- **Background hang-watchdog (180s)** — A watchdog is now wired into task heartbeats and the ticket engine. If a health check or any lab-runner task hangs beyond 180 seconds, the watchdog fires, preventing silent stalls.

### Data Flow Summary

```
inventory.json ──► Python tools ──► SSH fan-out ──► Node results
                                                        │
                                                        ▼
                                              Structured summary
                                              (returned to caller)

inventory.ini ──► Ansible playbook ──► SSH tasks ──► Node results
                                                        │
                                                        ▼
                                              Debug output
                                              (console report)
```

Both paths are **read-only** and **non-mutating**—they never change node state. The health layer is purely observational, making it safe to run at any time without risk of side effects.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 02:57 AM EST.*
