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
| `inspect_docker.py` | `lab-runner/tools/` | Per-node Docker inspection |
| `cluster_uptime.py` | `lab-runner/tools/` | Uptime & 1-min load average |
| `audit_node.py` | `lab-runner/tools/` | Read-only baseline & disk audit |
| `discover_nodes.py` | `lab-runner/tools/` | LAN scan to populate inventory |
| `create_tool.py` | `lab-runner/tools/` | Scaffold new tools on demand |
| `reset_sandbox.py` | `lab-runner/tools/` | Immutable overlayroot reset |
| `cluster-health.yml` | `homelab-iac/playbooks/` | Ansible uptime/disk/memory checks |
| `inventory.json` | `~/lab-runner/` | Central node registry |

All Python tools share a common architectural pattern: they read `~/lab-runner/inventory.json`, fan out SSH connections in parallel using `concurrent.futures.ThreadPoolExecutor` (max 8 workers), and return formatted text results. Each tool exposes a `run(**kwargs)` entry point, indicating they are designed to be called by the lab-runner orchestration layer rather than invoked directly from the command line.

---

## 2. What Each Tool Does

### `cluster_health.py`

Performs a fast, read-only health check across all discovered cluster nodes. For each node it detects the init system (systemd or sysvinit), checks core service status, and reports a summary. It is the go-to "is everything okay?" tool.

### `cluster_temps.py`

Reports CPU and GPU temperatures in Celsius across all discovered cluster nodes. Useful for thermal monitoring and identifying nodes under load or with cooling issues.

### `check_docker.py`

Checks the status of the Docker service and lists running containers on all cluster nodes. Provides a fleet-wide view of container health at a glance.

### `inspect_docker.py`

A targeted, per-node Docker inspection tool. Unlike `check_docker` (which fans out across all nodes), `inspect_docker` accepts a required `hostname` argument to target a single node from inventory. It can optionally accept a `container` name to retrieve recent log lines (default tail of 50). Output is capped at 10,000 characters. Container names are validated against a strict regex (`^[A-Za-z0-9_.-]+$`) to prevent injection.

### `cluster_uptime.py`

Reports uptime and 1-minute load average across all nodes in inventory. Quick way to spot recently rebooted machines or overloaded systems.

### `audit_node.py`

Runs a safe, read-only baseline and disk audit on a target node. Gathers system information, disk usage, and configuration state without making any changes.

### `discover_nodes.py`

Scans the local LAN to discover SSH-accessible cluster nodes. Detects OS, init system, hardware, RAM, GPU, and Docker status for each node, then updates both `inventory.json` and `inventory.md`. This is the tool that populates the node registry used by all other tools.

### `create_tool.py`

Scaffold tool for building new operational tools on demand. Only invoked when a user explicitly requests creation of a new tool. Recent hardening (commit `4cea7fc`) added fence/think stripping and syntax retry logic to improve reliability of generated code.

### `reset_sandbox.py`

Provides a verified reset of immutable overlayroot-based sandbox nodes. Recent commits added it to the mutating-tools confirmation gate (requiring explicit user approval before execution) and wired it to pass the `homelab-iac` `inventory.ini` while verifying boot timestamp changes post-reset.

---

## 3. How It Is Deployed & Wired Together

### Inventory-Driven Architecture

Every tool reads from `~/lab-runner/inventory.json` as its source of truth for node hostnames, IPs, SSH credentials, and roles. The `discover_nodes.py` tool populates this inventory by scanning the LAN. The `homelab-iac` repository maintains a parallel `inventory.ini` for Ansible playbooks.

### SSH Fan-Out Pattern

Tools use `concurrent.futures.ThreadPoolExecutor` with a maximum of 8 parallel workers. SSH connections are authenticated via a shared key path defined in `config.py` (`SSH_KEY_PATH`, `SSH_USER`). Each tool's `run(**kwargs)` function is called by the lab-runner orchestration layer, which handles task dispatch and result collection.

### Task Heartbeats & Hang Watchdog

A 180-second background hang-watchdog (commit `5bd72a6`) is wired into task heartbeats and the ticket engine. If a tool invocation exceeds 180 seconds without responding, the watchdog triggers, preventing stuck operations from blocking the pipeline.

### Mutating-Tool Confirmation Gate

Tools that make changes to nodes (such as `reset_sandbox`) are gated behind a confirmation mechanism. The lab-runner requires explicit user approval before executing mutating operations, reducing the risk of accidental state changes.

### Ansible Integration

The `cluster-health.yml` playbook in `homelab-iac/playbooks/` provides an alternative path for health checks using Ansible's inventory and module system, covering uptime, disk usage, and memory across all nodes defined in `inventory.ini`.

### Node Naming

Per commit `da25942`, the node formerly named `pi4-worker-01` has been renamed to `worker-01` consistently across telemetry metadata, triage logic, and inventory files.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 04:01 AM EST.*
