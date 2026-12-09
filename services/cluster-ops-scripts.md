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
- **Reports role-aware status**, meaning it adapts its checks based on what role a node serves in the cluster (e.g., GPU nodes get extra VRAM checks).

This is the go-to "is everything okay?" tool. It is safe to run at any time and makes no changes.

### `cluster_temps.py`

Reports CPU and GPU temperatures in Celsius across all discovered cluster nodes. This is critical for thermal monitoring in a homelab where nodes may be packed into small spaces. The tool reads from hardware sensors (e.g., `sensors` command for CPU, `nvidia-smi` for GPUs) and returns a consolidated temperature report.

### `check_docker.py`

Checks the status of the Docker service and lists running containers on all cluster nodes. This gives a quick overview of container health across the fleet — useful after reboots, deployments, or when troubleshooting a service outage.

### `cluster_uptime.py`

Reports uptime and 1-minute load average across all nodes in `inventory.json`. A simple but effective way to spot recently-rebooted nodes or machines under unexpected load.

### `audit_node.py`

Runs a safe, read-only baseline and disk audit on a target node. Unlike the cluster-wide tools, this focuses on a single node and provides deeper detail — disk usage breakdowns, partition layout, and system baseline information. Useful when onboarding a new node or investigating storage issues.

### `discover_nodes.py`

Scans the local LAN to discover SSH-accessible cluster nodes. For each discovered node it detects:

- **OS and init system**
- **Hardware specs** (CPU, RAM, GPU)
- **Docker status**

Results are written back to `inventory.json` and `inventory.md`, keeping the central registry current. This tool is the source of truth for which nodes exist in the cluster.

### `cluster-health.yml` (Ansible Playbook)

An Ansible playbook located in `homelab-iac/playbooks/` that performs uptime, disk, and memory checks across all nodes. This serves as an alternative to the Python tools for operators who prefer Ansible-driven workflows. It leverages the same inventory but runs through Ansible's SSH transport and task orchestration.

---

## 3. How It Is Wired Together

### Inventory-Driven Architecture

The entire tool suite is built around `~/lab-runner/inventory.json` as the single source of truth for node discovery. The flow works like this:

1. **Discovery** — `discover_nodes.py` scans the LAN, probes each responsive host via SSH, and writes node metadata (hostname, IP, OS, hardware, Docker status) into `inventory.json`.
2. **Execution** — Each monitoring tool reads `inventory.json` to get the list of target nodes, then fans out parallel SSH sessions using `ThreadPoolExecutor` with a maximum of 8 concurrent workers.
3. **Reporting** — Results are returned as formatted text strings, ready for display or further processing by the orchestration layer.

### Orchestration Layer

The tools are not designed for direct CLI invocation. Instead, they expose a `run(**kwargs)` entry point that the lab-runner orchestrator calls. This means:

- The orchestrator handles authentication, connection management, and result aggregation.
- Tools are composable — the orchestrator can chain multiple tools in sequence or run them concurrently.
- Recent orchestrator updates (commit `350d283`) added a 4-zone KV cache architecture, thread lifecycle management, and a context-aware `create_tool` gate, improving how tool results are cached and how new tools are dynamically created.

### Error Handling & Resilience

Recent commits have hardened the tool execution pipeline:

- **Tool parse/lint error cap** (commit `44e802c`): The harness now caps consecutive tool parse or lint errors at 2 retries before giving up, preventing infinite retry loops.
- **Defensive parsing** (commit `e81bcd5`): Added defensive tool JSON/Markdown parsing and error recovery to handle malformed responses gracefully.

### Ansible Alternative

For operators who prefer infrastructure-as-code workflows, `cluster-health.yml` in `homelab-iac/playbooks/` provides equivalent uptime, disk, and memory checks using Ansible's inventory and SSH transport. This playbook integrates with the Service Bringup SOP for new node onboarding, ensuring consistent health baselines are established before services are deployed.

### Key Design Principles

- **Read-only by default** — All monitoring tools are safe to run at any time without risk of side effects.
- **Parallel execution** — SSH fan-out with 8 workers keeps cluster-wide checks fast even as the node count grows.
- **Centralized inventory** — One `inventory.json` feeds all tools, eliminating configuration drift between monitoring utilities.
- **Orchestrator-native** — Tools are building blocks called by the orchestration layer, not standalone scripts, enabling composition and automation.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 03:53 PM EST.*
