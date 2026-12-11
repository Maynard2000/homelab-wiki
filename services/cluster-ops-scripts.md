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
| `fetch_url.py` | `lab-runner/tools/` | Fetch & extract readable plain text |
| `cluster-health.yml` | `homelab-iac/playbooks/` | Ansible uptime/disk/memory checks |
| `inventory.json` | `~/lab-runner/` | Central node registry |

---

## 2. What Each Tool Does (Plain English)

### Read-Only Diagnostics

- **`cluster_health.py`** — Runs a fast, read-only health check across all discovered cluster nodes in `inventory.json`. Role-aware, meaning it adapts checks based on each node's assigned role.
- **`cluster_temps.py`** — Reports CPU and GPU temperatures in Celsius across all discovered cluster nodes. Useful for spotting thermal throttling or failing fans before they cause outages.
- **`check_docker.py`** — Checks the status of the Docker service and lists running containers on all cluster nodes. Gives a quick fleet-wide view of container health.
- **`inspect_docker.py`** — Performs read-only Docker inspection over SSH on a single target node. Accepts a `hostname` argument (required), an optional `container` name, and a `tail` parameter (default 50 lines) for recent log output. Output is capped at 10,000 characters.
- **`cluster_uptime.py`** — Reports uptime and 1-minute load average across all nodes in `inventory.json`. Quick way to spot rebooted or overloaded machines.
- **`audit_node.py`** — Runs a safe, read-only baseline and disk audit on a target node from `inventory.json`. Useful for verifying disk usage, partition layout, and general system state.

### Discovery & Scaffolding

- **`discover_nodes.py`** — Scans the local LAN to discover SSH-accessible cluster nodes. Detects OS, init system, hardware, RAM, GPU, and Docker status, then updates both `inventory.json` and `inventory.md` automatically.
- **`create_tool.py`** — Scaffolds a new tool on demand. Only invoked when explicitly asked to create or build a new tool. Recent hardening (commit `4cea7fc`) added fence/think stripping and syntax retry logic to improve reliability of generated code.
- **`fetch_url.py`** — Fetches a URL and extracts readable plain text content from it.

### Mutating Operations

- **`reset_sandbox.py`** — Resets an immutable overlayroot sandbox to a clean state. This is a **mutating** tool and has been added to the mutating-tools confirmation gate (commit `e79e263`), meaning it requires explicit user confirmation before execution. It passes the `homelab-iac` `inventory.ini` and verifies the boot timestamp change after reset (commit `3aa41d3`).

### Ansible Playbook

- **`cluster-health.yml`** — An Ansible playbook in `homelab-iac/playbooks/` that performs uptime, disk, and memory checks across the cluster using the `homelab-iac` inventory.

---

## 3. How It Is Wired Together

### Inventory-Driven Architecture

All tools share a single source of truth: **`~/lab-runner/inventory.json`**. This file is populated and maintained by `discover_nodes.py`, which scans the LAN and records each node's hostname, IP, OS, hardware profile, and Docker status. Every diagnostic tool reads from this inventory to determine which nodes to target.

### SSH-Based Execution

Tools like `inspect_docker.py` connect to nodes over SSH using credentials defined in a shared `config.py` module (`SSH_USER`, `SSH_KEY_PATH`). This avoids password prompts and enables parallel execution across the fleet.

### Tool Registration & Metadata

Each tool declares a `TOOL_NAME` and `TOOL_DESC` constant, which the lab-runner framework uses for registration, argument parsing, and invocation. The `create_tool.py` scaffolder generates this boilerplate automatically.

### Confirmation Gates for Mutating Tools

Recent commits have hardened the safety model:

- **`reset_sandbox.py`** is now gated behind a mutating-tools confirmation gate, requiring explicit user approval before any state change.
- **`create_tool.py`** has improved fence/think stripping and syntax retry to prevent malformed tool generation.

### Background Watchdog

Commit `5bd72a6` wired a **180-second background hang-watchdog** into task heartbeats and the ticket engine. If a tool or task stops sending heartbeats for 180 seconds, the watchdog triggers, preventing hung operations from blocking the pipeline.

### Node Naming

Commit `da25942` renamed `pi4-worker-01` to `worker-01` across telemetry metadata, triage, and inventory files, standardizing node naming conventions.

### Data Flow Summary

1. **`discover_nodes.py`** scans LAN → writes `inventory.json`
2. Diagnostic tools read `inventory.json` → SSH into each node → collect metrics
3. Results are returned to the lab-runner framework for display or ticketing
4. The hang-watchdog monitors heartbeats throughout execution
5. Mutating tools (`reset_sandbox`) pass through a confirmation gate before execution

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 09:30 PM EST.*
