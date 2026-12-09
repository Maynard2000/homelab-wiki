# Cluster Operations & Monitoring Scripts

## Overview

The homelab maintains a suite of operational tools and an Ansible playbook for monitoring cluster health, temperature sensors, Docker container status, and uptime across all nodes. These tools live primarily in the `lab-runner/tools/` directory and are orchestrated through a shared node inventory (`~/lab-runner/inventory.json`), enabling fast, parallel diagnostics without manual SSH into each machine.

---

## 1. What Is Installed & Configured

| Component | Location | Purpose |
|-----------|----------|---------|
| `cluster_health.py` | `lab-runner/tools/` | Role-aware health check across all nodes |
| `cluster_temps.py` | `lab-runner/tools/` | CPU & GPU temperature readings |
| `check_docker.py` | `lab-runner/tools/` | Docker service status & containers |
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

- **Detects the init system** — if a node uses OpenRC (`init: "openrc"`), it runs `rc-status --crashed`; otherwise it runs `systemctl --failed --no-legend` to find failed units.
- **Reports node role and status** in a consolidated summary, making it the quickest way to spot a misbehaving node.

### `cluster_temps.py`

Reports CPU and GPU temperatures in Celsius across all discovered cluster nodes. Useful for thermal monitoring and identifying nodes under sustained load or with cooling issues.

### `check_docker.py`

Checks the status of the Docker service and lists running containers on all cluster nodes. This gives a fleet-wide view of containerized workloads at a glance.

### `cluster_uptime.py`

Reports uptime and 1-minute load average across all nodes in `inventory.json`. This is the go-to tool for spotting recently rebooted nodes or those under heavy load.

### `audit_node.py`

Runs a safe, read-only baseline and disk audit on a target node. Unlike the fleet-wide tools, this focuses on a single node and provides deeper inspection of disk usage and system baselines.

### `discover_nodes.py`

Scans the local LAN to discover SSH-accessible cluster nodes. It detects each node's OS, init system, hardware, RAM, GPU, and Docker status, then updates both `inventory.json` and `inventory.md`. This is the tool that keeps the node inventory current.

### `cluster-health.yml` (Ansible Playbook)

An Ansible playbook in `homelab-iac/playbooks/` that performs uptime, disk, and memory checks across the cluster. This complements the Python tools and can be run via `ansible-playbook` for infrastructure-as-code workflows.

---

## 3. How It Is Deployed & Wired Together

### Inventory-Driven Architecture

All tools depend on `~/lab-runner/inventory.json` as the single source of truth for node addresses, hostnames, init systems, and Docker availability. The `discover_nodes` tool populates this file by scanning the LAN.

### Orchestration Layer

Each tool's `run(**kwargs)` signature means they are invoked programmatically by the lab-runner orchestrator — not by hand. The orchestrator can call tools in sequence or parallel, passing arguments like target node or check type.

### Parallel SSH Fan-Out

Tools use `ThreadPoolExecutor` with a maximum of 8 concurrent workers to SSH into nodes simultaneously. This keeps fleet-wide checks fast even as the cluster grows.

### Recent Orchestrator Changes

Per recent commits, the orchestrator now includes:

- **4-zone KV cache architecture** with thread lifecycle management for improved tool execution context.
- **Context-aware `create_tool` gate** — the `create_tool` function is only invoked when a user explicitly requests building a new tool.
- **Tool error cap** — consecutive tool parse/lint errors are capped at 2 retries in the harness, preventing runaway error loops.

### Service Bringup SOP

When deploying new services alongside these monitoring tools, the homelab follows a documented SOP (`homelab-iac/runbooks/service-bringup-sop.md`) that covers node selection, memory/VRAM budgeting, port availability checks, and secrets handling.

---

## Quick Reference: Tool Capabilities

| Tool | Scope | Key Output |
|------|-------|------------|
| `cluster_health` | All nodes | Failed services |
| `cluster_temps` | All nodes | CPU/GPU temps (°C) |
| `check_docker` | All nodes | Container list |
| `cluster_uptime` | All nodes | Uptime & load avg |
| `audit_node` | Single node | Disk & baseline |
| `discover_nodes` | LAN scan | Updated inventory |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 03:28 AM EST.*
