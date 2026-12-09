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

### Python Tools (lab-runner)

These tools are registered in the lab-runner tool registry and invoked programmatically. They read node addresses from `inventory.json` and execute commands over SSH.

- **`cluster_health`** — Runs a fast, read-only health check across all discovered cluster nodes. Covers uptime, disk, memory, temperatures, failed systemd services, and Docker container status in a single pass.
- **`cluster_uptime`** — Reports uptime and 1-minute load average across all nodes in `inventory.json`.
- **`cluster_temps`** — Reports CPU and GPU temperatures in Celsius across all discovered cluster nodes.
- **`check_docker`** — Checks the status of the Docker service and lists running containers on all cluster nodes.
- **`audit_node`** — Runs a safe, read-only baseline and disk audit on a single target node from `inventory.json`.
- **`discover_nodes`** — Scans the local LAN to discover SSH-accessible cluster nodes, detects their OS, init system, hardware, RAM, GPU, and Docker status, and updates `inventory.json` and `inventory.md`.

---

## 3. How It Is Wired Together

### Data Flow

```
inventory.json  ──►  Python tools (SSH fan-out)  ──►  lab-runner tool registry
       ▲                                                        │
  discover_nodes                                       operator / AI agent
       │                                                        │
  LAN scan  ◄──────────────────────────────────────────────────┘
```

1. **Discovery** — `discover_nodes` scans the LAN, probes each host over SSH, and writes discovered nodes (hostname, IP, OS, hardware, Docker status) into `inventory.json`.
2. **Health checks** — Each Python tool reads `inventory.json` to get the node list, then fans out SSH commands concurrently to collect metrics.
3. **Ansible path** — `cluster-health.yml` uses the Ansible inventory (managed separately in `homelab-iac/`) and runs sequentially against all hosts.

### Known Node Docker Status (from last run)

| Node | Docker Status |
|------|---------------|
| `pihole` | Active — running `caddy:2-alpine` |
| `sandbox` | Active — no containers |
| `ai-master` | Active — no containers |
| `orin-nano` | Active — running `otterwiki:2`, `qdrant:latest` |
| `agx-orin` | Active — no containers |
| `maynard-Z170N-Gaming-5` | Error (exit status 4) |
| `appliance` | Error encountered |

### Invocation

- **On demand via lab-runner**: The operator or AI agent calls any tool by name (e.g., `cluster_health()`, `check_docker()`). Results are returned inline.
- **On demand via Ansible**: Run `ansible-playbook cluster-health.yml` from the `homelab-iac/` directory. Output is printed per-host via debug messages.

There is no automated scheduling—both paths are manual, keeping the monitoring footprint minimal and avoiding unnecessary background load on the cluster.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 08:36 AM EST.*
