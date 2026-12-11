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

Each task registers its output and uses `debug` to display it. The playbook sets `gather_facts: yes` so Ansible collects OS and hardware facts before running the checks. All tasks are marked `changed_when: false` since they are purely read-only diagnostics.

### Python Tools (lab-runner registry)

These tools are invoked programmatically by the lab-runner agent and share a common pattern: they read `inventory.json` for node addresses, SSH into each node concurrently, and return structured results.

- **`cluster_health`** — Fast, read-only health check across all discovered nodes. Covers uptime, disk, memory, temperatures, failed systemd services, and Docker status in a single pass.
- **`cluster_uptime`** — Reports uptime and 1-minute load average across all nodes. Lightweight and useful for a quick "is everything alive?" check.
- **`cluster_temps`** — Reports CPU and GPU temperatures in Celsius across all nodes. Useful for spotting thermal issues on compact hardware like the Orin Nano and AGX Orin.
- **`check_docker`** — Checks Docker service status and lists running containers on all cluster nodes. Recent runs confirmed Docker active on `pihole`, `sandbox`, `ai-master`, `orin-nano`, and `agx-orin`, with errors on `maynard-Z170N-Gaming-5` and `appliance`.
- **`audit_node`** — Runs a safe, read-only baseline and disk audit on a single target node from `inventory.json`. Useful for deep-diving into one machine without sweeping the whole cluster.

### Supporting Infrastructure

- **`topology.py`** — Aggregates node metadata (roles, IPs, hardware) into a unified topology view consumed by other tools.
- **`inventory.json`** — The single source of truth for node addresses, roles, and capabilities. Updated by the `discover_nodes` tool when new hardware is added to the LAN.

---

## 3. How It Is Deployed and Wired Together

### Deployment Model

Everything is **on-demand**—no systemd timers or cron jobs drive periodic sweeps. The operator (or the lab-runner agent) triggers checks when needed:

- **Ansible path:** Run `ansible-playbook homelab-iac/playbooks/cluster-health.yml` from the control node. Ansible reads `inventory.ini` (or equivalent) from `homelab-iac/`, SSHes into each host, executes the three diagnostic commands, and prints results to stdout.
- **Python tool path:** The lab-runner agent invokes tools like `cluster_health()` or `check_docker()` through its tool registry. Each tool loads `~/lab-runner/inventory.json`, opens concurrent SSH sessions to every node, runs the relevant commands, and returns a structured summary.

### Data Flow

```
Operator / Agent
       │
       ▼
  Tool Registry ──► cluster_health / check_docker / etc.
       │                        │
       │  reads                 │ SSH (concurrent)
       ▼                        ▼
  inventory.json          All cluster nodes
                                  │
                                  ▼
                            Command output
                            (uptime, df, free,
                             systemctl, docker ps)
                                  │
                                  ▼
                            Structured result
                            returned to agent
```

### Key Ports and Protocols

- **SSH (port 22)** — All health checks use SSH. The lab-runner agent and Ansible both rely on key-based authentication to reach nodes without passwords.
- **No additional ports** are opened for monitoring—these are pull-based, on-demand checks, not a continuous metrics pipeline.

### Recent Changes

Recent commits renamed `pi4-worker-01` to `worker-01` in telemetry metadata, triage, and inventory. A 180-second background hang-watchdog was wired into task heartbeats and the ticket engine, providing automatic detection if a health check or tool invocation stalls. The `reset_sandbox` tool was added with a mutating-tools confirmation gate, allowing safe overlayroot resets verified against the `homelab-iac` inventory.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 08:23 PM EST.*
