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

- **Detects the init system** (systemd, etc.) to determine how to query services.
- **Checks core vitals** — CPU load, memory usage, and disk space.
- **Reports role-aware status** based on the node's assigned role in the inventory.

This is the go-to "is everything okay?" tool. It is safe to run at any time and makes no changes.

### `cluster_temps.py`

Reports CPU and GPU temperatures in Celsius across all discovered cluster nodes. Useful for:

- Spotting thermal throttling before it causes instability.
- Verifying cooling effectiveness after physical maintenance.
- Monitoring GPU temperatures during inference or transcoding workloads.

### `check_docker.py`

Checks the status of the Docker service and lists running containers on all cluster nodes. It answers two questions:

- Is the Docker daemon running on each node?
- Which containers are currently active?

This is essential for verifying that services deployed via Docker (reverse proxies, media servers, monitoring stacks) are alive after reboots or updates.

### `cluster_uptime.py`

Reports uptime and 1-minute load average across all nodes. A quick way to:

- Confirm nodes have not unexpectedly rebooted.
- Identify nodes under heavy load that may need investigation.

### `audit_node.py`

Runs a safe, read-only baseline and disk audit on a target node from `inventory.json`. It captures:

- Disk usage and partition layout.
- System baseline information for comparison over time.

Useful before and after maintenance windows to verify no unintended changes occurred.

### `discover_nodes.py`

Scans the local LAN to discover SSH-accessible cluster nodes. For each discovered node it detects:

- OS and init system
- Hardware specs (CPU, RAM, GPU)
- Docker status

Results are written to both `inventory.json` and `inventory.md`, keeping the central registry current as nodes are added or removed.

---

## 3. How It Is Deployed & Wired Together

### Inventory-Driven Architecture

All tools depend on `~/lab-runner/inventory.json` as the single source of truth for node addresses, roles, and capabilities. The discovery tool (`discover_nodes.py`) populates this file; all other tools consume it.

### Parallel Execution Model

Each tool uses `concurrent.futures.ThreadPoolExecutor` with a maximum of 8 workers to SSH into nodes in parallel. This keeps diagnostic runs fast even as the cluster grows. Results are collected and returned as formatted text.

### Orchestration Layer

Tools are not invoked directly from the command line. Instead, they expose a `run(**kwargs)` entry point consumed by the lab-runner orchestration layer. This allows the orchestrator to:

- Call tools programmatically during automated health checks.
- Apply a 4-zone KV cache architecture for context-aware tool execution.
- Gate tool creation through a `create_tool` function that only fires when explicitly requested.
- Cap consecutive tool parse/lint errors at 2 retries to prevent runaway loops.

### Ansible Playbook

The `cluster-health.yml` playbook in `homelab-iac/playbooks/` provides an alternative path for uptime, disk, and memory checks using Ansible's native SSH transport. This is useful for:

- Ad-hoc checks from a management node without Python dependencies.
- Integrating health checks into CI/CD or scheduled cron jobs via `ansible-playbook`.

### Recent Changes

Recent commits have focused on hardening the orchestration layer:

- **4-zone KV cache architecture** with thread lifecycle management for better context handling.
- **Defensive tool JSON/Markdown parsing** with error recovery to prevent crashes on malformed responses.
- **Centralized path/markdown linting** in `_wiki_guard` for consistent output formatting.
- **Node inventory state updates** ensuring the registry reflects current cluster membership.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 09:40 AM EST.*
