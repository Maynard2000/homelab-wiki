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

These tools are registered in the lab-runner tool registry and invoked programmatically. They all read from `inventory.json` for node discovery.

- **`cluster_health`** — Runs a fast, read-only health check across all discovered cluster nodes. Covers uptime, disk, memory, temperatures, failed systemd services, and Docker container status in a single pass.
- **`cluster_uptime`** — Reports uptime and 1-minute load average across all nodes. Useful for spotting overloaded machines at a glance.
- **`cluster_temps`** — Reports CPU and GPU temperatures in Celsius across all nodes. Critical for catching thermal issues on compact hardware like the Orin Nano and AGX Orin.
- **`check_docker`** — Checks the status of the Docker service and lists running containers on all cluster nodes. Recent runs confirmed Docker active on `pihole` (running `caddy:2-alpine`), `orin-nano` (running `otterwiki:2` and `qdrant:latest`), `sandbox`, `ai-master`, and `agx-orin`. Some nodes (`maynard-Z170N-Gaming-5`, `appliance`) returned non-zero exit codes, indicating Docker may not be installed or configured there.
- **`audit_node`** — Runs a safe, read-only baseline and disk audit on a single target node from inventory. More detailed than the cluster-wide checks; useful for deep-diving into one machine.

### Supporting Tools

- **`discover_nodes`** — Scans the local LAN to discover SSH-accessible cluster nodes, detects their OS, init system, hardware, RAM, GPU, and Docker status, then updates `inventory.json` and `inventory.md`. This is how the node inventory stays current.
- **`topology.py`** — Aggregates node topology data for the lab-runner orchestrator.

---

## 3. How It Is Deployed and Wired Together

### Execution Flow

1. **Inventory discovery** — `discover_nodes` scans the LAN, populates `inventory.json` with hostnames, IPs, OS details, and hardware specs.
2. **On-demand invocation** — The operator (or the orchestrator) calls a health tool by name. The tool reads `inventory.json`, opens concurrent SSH sessions to each node, runs the relevant commands, and returns structured results.
3. **Ansible path** — Alternatively, `ansible-playbook cluster-health.yml` is run manually from `homelab-iac/`. It targets all hosts in the Ansible inventory and prints uptime, disk, and memory output via debug messages.

### Data Flow

```
inventory.json ──► Python tools ──► SSH ──► Remote nodes
                                          │
                                          ▼
                                   Command output
                                   (uptime, df, free,
                                    sensors, docker ps)
                                          │
                                          ▼
                                   Structured results
                                   returned to caller
```

### Key Design Points

- **No persistent service** — These are pull-based, on-demand tools. There is no systemd timer or cron job automating periodic sweeps in the current codebase.
- **Read-only by design** — Every tool and playbook task is strictly diagnostic. No configuration changes, restarts, or writes occur.
- **Concurrent SSH** — The Python tools open parallel SSH connections to all nodes, making cluster-wide checks fast even as the node count grows.
- **Inventory-driven** — Both the Ansible playbook and Python tools rely on a maintained inventory. The `discover_nodes` tool keeps `inventory.json` current by scanning the LAN and detecting new or changed nodes.

### Recent Node Status Snapshot

From the latest `check_docker` run, the following nodes were confirmed reachable:

| Node | Docker Status |
|------|---------------|
| `pihole` | Active — `caddy:2-alpine` |
| `orin-nano` | Active — `otterwiki:2`, `qdrant` |
| `sandbox` | Active — no containers |
| `ai-master` | Active — no containers |
| `agx-orin` | Active — no containers |
| `maynard-Z170N-Gaming-5` | Error (exit 4) |
| `appliance` | Error |

Nodes returning errors likely lack Docker or have a misconfigured daemon. These are candidates for follow-up investigation or removal from the Docker-check scope.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 11:43 AM EST.*
