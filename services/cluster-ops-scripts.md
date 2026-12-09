# Cluster Operations & Monitoring Scripts

## Overview

The homelab maintains a suite of operational tools and an Ansible playbook for monitoring cluster health, temperature sensors, Docker container status, and uptime across all nodes. These tools live primarily in the `lab-runner/tools/` directory and are orchestrated through a shared node inventory (`~/lab-runner/inventory.json`), enabling fast, parallel diagnostics without manual SSH into each machine.

---

## 1. What Is Installed & Configured

| Component | Location | Purpose |
|-----------|----------|---------|
| `cluster_health.py` | `lab-runner/tools/` | Role-aware health check |
| `cluster_temps.py` | `lab-runner/tools/` | CPU & GPU temperature readings |
| `check_docker.py` | `lab-runner/tools/` | Docker service & containers |
| `cluster_uptime.py` | `lab-runner/tools/` | Uptime & 1-min load average |
| `audit_node.py` | `lab-runner/tools/` | Read-only baseline & disk audit |
| `discover_nodes.py` | `lab-runner/tools/` | LAN scan to populate inventory |
| `cluster-health.yml` | `homelab-iac/playbooks/` | Ansible uptime/disk/memory checks |
| `inventory.json` | `~/lab-runner/` | Central node registry |

All Python tools share a common architectural pattern: they read `~/lab-runner/inventory.json`, fan out SSH connections in parallel using `concurrent.futures.ThreadPoolExecutor` (max 8 workers), and return formatted text results. Each tool exposes a `run(**kwargs)` entry point, indicating they are designed to be called by the lab-runner orchestration layer rather than invoked directly from the command line.

---

## 2. What Each Tool Does

### `cluster_health.py`

Performs a fast, read-only health check across all discovered cluster nodes. For each node it:

- **Detects the init system** (systemd, etc.) to determine which services to query.
- **Checks core system vitals** — memory usage, disk space, and load averages.
- **Reports role-aware status** — adjusts checks based on the node's assigned role in the inventory (e.g., GPU nodes get VRAM checks, Docker hosts get container counts).
- Returns a consolidated text summary suitable for display or further processing.

### `cluster_temps.py`

Reports CPU and GPU temperatures in Celsius across all discovered cluster nodes. This is critical for thermal monitoring in a dense homelab environment where overheating can cause silent throttling or hardware damage. The tool reads sensor data via SSH on each node and aggregates results into a single report.

### `check_docker.py`

Checks the status of the Docker service and lists running containers on all cluster nodes. This provides a quick overview of containerized workloads across the cluster — useful for verifying that services like Pi-hole, Jellyfin, or other containers are running as expected after a reboot or deployment.

### `cluster_uptime.py`

Reports uptime and 1-minute load average across all nodes in `inventory.json`. This is the simplest diagnostic — useful for quickly confirming which nodes recently rebooted or are under heavy load.

### `audit_node.py`

Runs a safe, read-only baseline and disk audit on a target node. Unlike the cluster-wide tools, this focuses on a single node and provides deeper inspection of disk usage, partition layout, and system configuration — useful when onboarding a new node or troubleshooting storage issues.

### `discover_nodes.py`

Scans the local LAN to discover SSH-accessible cluster nodes. It detects each node's OS, init system, hardware specs, RAM, GPU, and Docker status, then updates both `inventory.json` and `inventory.md`. This is the bootstrap tool — it populates the inventory that all other tools depend on.

### `cluster-health.yml` (Ansible Playbook)

An Ansible playbook in `homelab-iac/playbooks/` that performs uptime, disk, and memory checks across the cluster. This serves as an alternative to the Python tools for operators who prefer Ansible-native workflows.

---

## 3. How It Is Deployed & Wired Together

### Inventory-Driven Architecture

The entire tool suite is driven by `~/lab-runner/inventory.json`. This file is the single source of truth for which nodes exist, their IP addresses, roles, and capabilities. The workflow is:

1. **Bootstrap:** Run `discover_nodes.py` to scan the LAN and populate `inventory.json`.
2. **Monitor:** Run any of the cluster-wide tools (`cluster_health`, `cluster_temps`, `check_docker`, `cluster_uptime`) which read the inventory and SSH into each node in parallel.
3. **Audit:** Use `audit_node.py` for deep-dive inspection of a specific node.

### Orchestration Layer

The tools are not designed for direct CLI invocation. Instead, they expose a `run(**kwargs)` entry point consumed by the lab-runner orchestration layer. This means:

- Tools are called programmatically, not via `python3 cluster_health.py`.
- The orchestrator handles tool selection, argument passing, and result formatting.
- Recent orchestrator updates (commit `350d283`) added a 4-zone KV cache architecture, thread lifecycle management, and a context-aware `create_tool` gate — improving how the orchestrator manages tool execution state and prevents runaway tool creation.

### Error Handling & Resilience

Recent commits have hardened the tool execution pipeline:

- **Tool parse/lint error cap** (commit `44e802c`): The harness now caps consecutive tool parse or lint errors at 2 retries before giving up, preventing infinite retry loops.
- **Defensive parsing** (commit `e81bcd5`): Added defensive tool JSON/Markdown parsing and error recovery to handle malformed responses gracefully.
- **Wiki guard centralization** (commits `c1c32d0`, `5c1e1ca`): Path and Markdown linting, along with error recovery, are centralized in `_wiki_guard` with a max 4-column mobile table linter enforced.

### Data Flow Summary

```
LAN Scan → discover_nodes.py → inventory.json
                                    ↓
                    ┌───────────────┼───────────────┐
                    ↓               ↓               ↓
             cluster_health   cluster_temps    check_docker
                    ↓               ↓               ↓
              SSH (parallel, ThreadPoolExecutor, max 8 workers)
                    ↓               ↓               ↓
                Node 1          Node 2          Node N
                    ↓               ↓               ↓
              Formatted text results → orchestrator → user
```

### Service Bringup Context

When new services are added to the cluster, the **Service Bringup SOP** (`homelab-iac/runbooks/service-bringup-sop.md`) applies. It requires node selection based on resource requirements, memory/VRAM budget verification, port availability checks, and secure secrets handling. The monitoring tools described here are used post-deployment to verify service health across the cluster.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 12:46 PM EST.*
