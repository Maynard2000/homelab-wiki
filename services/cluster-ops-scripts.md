# Cluster Operations & Monitoring Scripts

## Overview

The homelab maintains a suite of Python-based operational tools and an Ansible playbook for monitoring cluster health, temperature sensors, Docker container status, and uptime across all nodes. These tools live primarily in the `lab-runner/tools/` directory and are orchestrated through a shared node inventory (`~/lab-runner/inventory.json`), enabling fast, parallel diagnostics without manual SSH into each machine.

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

- **Detects the init system** (systemd, etc.) to determine service management capabilities
- **Gathers baseline metrics** such as memory usage, disk space, and running services
- **Reports node role** based on inventory metadata (e.g., GPU node, storage node)

This is the primary "all-clear" check before or after maintenance windows.

### `cluster_temps.py`

Reports CPU and GPU temperatures in Celsius across all discovered cluster nodes. Useful for:

- Identifying thermal throttling under load
- Monitoring ambient temperature changes after physical adjustments
- Verifying cooling adequacy before sustained workloads

### `check_docker.py`

Checks the status of the Docker service and lists running containers on all cluster nodes. This provides a quick overview of:

- Whether the Docker daemon is active on each node
- Which containers are currently running
- Any stopped or unhealthy containers that may need attention

### `cluster_uptime.py`

Reports uptime and 1-minute load average across all nodes in `inventory.json`. This is the simplest diagnostic—useful for confirming nodes haven't rebooted unexpectedly or are under unusual load.

### `audit_node.py`

Runs a safe, read-only baseline and disk audit on a target node from `inventory.json`. Unlike the cluster-wide tools, this focuses on a single node and provides deeper inspection of disk usage, partition layout, and system configuration.

### `discover_nodes.py`

Scans the local LAN to discover SSH-accessible cluster nodes. It detects:

- Operating system and init system
- Hardware specs (CPU, RAM, GPU)
- Docker availability

Results are written back to `inventory.json` and `inventory.md`, keeping the node registry current without manual editing.

---

## 3. How It Is Deployed & Wired Together

### Shared Inventory Pattern

All tools depend on `~/lab-runner/inventory.json` as the single source of truth for node addresses, roles, and SSH credentials. The `discover_nodes.py` tool bootstraps or refreshes this file by scanning the LAN. Once populated, every other tool reads from it to determine which nodes to contact.

### Parallel SSH Execution

Each tool uses Python's `concurrent.futures.ThreadPoolExecutor` with a maximum of 8 workers to SSH into nodes in parallel. This keeps diagnostic runs fast even as the cluster grows. The `run(**kwargs)` entry point means these tools are invoked programmatically by the lab-runner orchestration layer (the LLM-driven tool harness), not typically from a shell prompt.

### Ansible Playbook

The `cluster-health.yml` playbook in `homelab-iac/playbooks/` provides an alternative, Ansible-native path for uptime, disk, and memory checks. This is useful for CI/CD integration or when running checks from a dedicated management node without the Python tooling.

### Tool Registration

Tools are registered in the lab-runner's tool index (`wiki.home/tools/index.md`) and are available for invocation through the orchestrator. The orchestrator's 4-zone KV cache architecture and thread lifecycle management (per recent commits) ensure that tool invocations are context-aware and resource-bounded.

### Recent Changes

Recent commits have added dynamic LLM node support, mode-aware routing (Agent/Brainstorm/Raw themes), and dedicated Profile/Machines tabs to the orchestration layer. The tool harness now caps consecutive tool parse/lint errors at 2 retries, improving reliability when tools return unexpected output.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 10:56 PM EST.*
