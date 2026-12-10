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

---

## 2. What Each Tool Does (Plain English)

### Read-Only Diagnostics

- **`cluster_health.py`** — Runs a fast, read-only health check across all discovered cluster nodes in `inventory.json`. Role-aware, meaning it adapts checks based on each node's assigned role.
- **`cluster_temps.py`** — Reports CPU and GPU temperatures in Celsius across all discovered cluster nodes. Useful for spotting thermal issues before they cause throttling.
- **`check_docker.py`** — Checks the status of the Docker service and lists running containers on all cluster nodes. A quick way to confirm containers are up after a reboot or deploy.
- **`inspect_docker.py`** — Runs read-only Docker inspection over SSH on a *target* cluster node. Accepts a `hostname` argument (required), an optional `container` name, and a `tail` parameter (default 50 log lines). Validates container names against a strict regex (`^[A-Za-z0-9_.-]+$`) and caps output at 10,000 characters.
- **`cluster_uptime.py`** — Reports uptime and 1-minute load average across all nodes. A lightweight pulse-check for the cluster.
- **`audit_node.py`** — Runs a safe, read-only baseline and disk audit on a target node from `inventory.json`.

### Discovery & Scaffolding

- **`discover_nodes.py`** — Scans the local LAN to discover SSH-accessible cluster nodes, detects their OS, init system, hardware, RAM, GPU, and Docker status, then updates both `inventory.json` and `inventory.md`.
- **`create_tool.py`** — Scaffolds a new tool on demand. Only invoked when explicitly asked to create or build a new tool. Recent hardening (commit `4cea7fc`) added fence/think stripping and syntax retry logic to make scaffolding more robust.

### Mutating Operations

- **`reset_sandbox.py`** — Resets an immutable overlayroot sandbox. This is a *mutating* tool, meaning it changes node state. Recent commits added it to the mutating-tools confirmation gate (commit `e79e263`) and wired it to pass the `homelab-iac` `inventory.ini` and verify boot timestamp changes after reset (commit `3aa41d3`).

---

## 3. How It Is Wired Together

### Shared Architecture

All Python tools follow a common pattern:

1. **Inventory-driven** — Each tool reads `~/lab-runner/inventory.json` to discover target nodes. No hardcoded IPs.
2. **Parallel SSH fan-out** — Connections are dispatched using `concurrent.futures.ThreadPoolExecutor` with a maximum of 8 workers, enabling fast parallel diagnostics.
3. **`run(**kwargs)` entry point** — Every tool exposes a `run()` function, designed to be called by the lab-runner orchestration layer rather than invoked directly from the command line.
4. **Shared config** — SSH credentials (`SSH_USER`, `SSH_KEY_PATH`) are imported from a shared `config` module.

### Recent Infrastructure Changes

- **Node rename** — `pi4-worker-01` was renamed to `worker-01` across telemetry metadata, triage scripts, and inventory files (commit `da25942`). Any references to the old hostname in dashboards or configs should be updated.
- **Hang-watchdog** — A 180-second background hang-watchdog was wired into task heartbeats and the ticket engine (commit `5bd72a6`). This provides automatic detection if a tool or task stalls during execution.
- **Mutating-tool gate** — `reset_sandbox` is now subject to a confirmation gate, preventing accidental execution. This aligns with the principle that mutating operations require explicit user approval.

### Ansible Integration

The `cluster-health.yml` playbook in `homelab-iac/playbooks/` provides a complementary Ansible-based approach for uptime, disk, and memory checks. While the Python tools offer fast parallel SSH diagnostics, the Ansible playbook integrates with the broader infrastructure-as-code workflow and can be invoked through standard `ansible-playbook` commands.

### Data Flow Summary

```
User Request
  → Lab-Runner Orchestration Layer
    → Tool.run(**kwargs)
      → Read inventory.json
      → ThreadPoolExecutor (max 8 workers)
        → SSH to each node
        → Collect results
      → Return formatted text
```

The mutating-tool confirmation gate sits between the orchestration layer and tool execution for tools like `reset_sandbox`, adding a safety checkpoint before state-changing operations proceed.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 03:14 PM EST.*
