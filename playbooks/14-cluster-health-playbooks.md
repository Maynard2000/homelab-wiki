# Cluster Health & Monitoring Playbooks

## Overview

The homelab cluster health and monitoring stack consists of two complementary layers: an **Ansible playbook** for ad-hoc, on-demand health checks across all nodes, and a **Python-based tool suite** (`lab-runner`) that provides programmatic, concurrent health telemetry. Together they give the operator a fast, role-aware picture of every node's uptime, disk usage, memory pressure, temperature sensors, failed services, and Docker container status.

---

## 1. What Is Installed / Configured

| Component | Location | Type |
|-----------|----------|------|
| `cluster-health.yml` | `homelab-iac/playbooks/` | Ansible playbook |
| `cluster_health.py` | `lab-runner/tools/` | Python tool (SSH-based) |
| `cluster_temps.py` | `lab-runner/tools/` | Python tool (SSH-based) |
| `check_docker.py` | `lab-runner/tools/` | Python tool (SSH-based) |
| `cluster_uptime.py` | `lab-runner/tools/` | Python tool (SSH-based) |
| `audit_node.py` | `lab-runner/tools/` | Python tool (SSH-based) |
| `discover_nodes.py` | `lab-runner/tools/` | Python tool (LAN scanner) |
| `inventory.json` | `~/lab-runner/` | Node inventory (JSON) |

---

## 2. What Each Service / Component Does

### `cluster-health.yml` (Ansible Playbook)

A straightforward diagnostic playbook that runs against **all hosts** in the Ansible inventory (`homelab-iac/inventory.ini`). It performs three checks and prints the results:

| Task | Command | Purpose |
|------|---------|---------|
| Check system uptime | `uptime` | How long each node has been running |
| Check disk usage | `df -h` | Filesystem capacity and free space |
| Check memory usage | `free -h` | RAM and swap consumption |

All tasks are marked `changed_when: false` — they are purely informational and never alter system state. Results are captured via `register` and displayed with `debug` modules.

### `check_docker.py` (Python Tool)

Checks the Docker daemon status and lists running containers across all cluster nodes. It:

- Reads `inventory.json` to discover nodes with `docker: true`
- SSHes into each node and runs a probe command that checks `systemctl is-active docker`
- If Docker is active, runs `docker ps` to list container ID, name, image, and status
- Uses `ThreadPoolExecutor` for concurrent execution across nodes
- Skips nodes where `docker` is not flagged in the inventory

### `cluster_temps.py` (Python Tool)

Queries temperature sensors across cluster nodes via SSH. Results are parsed into a structured map by `topology.py` for aggregation and display.

### `cluster_uptime.py` (Python Tool)

Collects uptime data from all nodes via SSH. Output is parsed line-by-line into a `host: value` map for programmatic consumption.

### `topology.py` (Aggregator)

The central orchestrator that calls registered tools (`cluster_temps`, `cluster_uptime`, health checks) and merges their raw output into structured maps. It also provides an `render_svg()` function that generates a visual SVG status dashboard — falling back to a notice if `inventory.json` is missing.

---

## 3. How It Is Deployed & Wired Together

### Data Flow

```
inventory.json
      │
      ▼
┌─────────────────────────────┐
│  lab-runner tool registry   │
│  (topology.py dispatches)   │
└─────────┬───────────────────┘
          │ SSH (concurrent)
          ▼
   ┌──────────────┐
   │  Cluster Nodes │
   │  (uptime, df,  │
   │   free, temps, │
   │   docker ps)   │
   └──────────────┘
          │
          ▼
   Parsed maps → SVG render / CLI output
```

### Key Wiring Details

- **SSH execution**: All Python tools use a shared `_exec.py` module providing `run_ssh()` with configurable timeouts (8s command, 3s connect) and tagging for logging
- **Inventory source**: `inventory.json` is the single source of truth for node hostnames, IPs, and role flags (`docker`, etc.)
- **Concurrency**: `ThreadPoolExecutor` fans out SSH probes to all nodes in parallel, keeping total wall-clock time low
- **Ansible path**: `cluster-health.yml` uses standard Ansible SSH transport against `inventory.ini` — independent of the Python tooling but serves the same diagnostic purpose for manual/operator use
- **SVG rendering**: `topology.py` reads `inventory.json` and tool output to produce a lightweight SVG dashboard without requiring a web server

### Recent Hardening (from commits)

- **2-stage stall abort** in watchdog logic prevents hung SSH sessions from blocking the entire health sweep
- **Ticket dedup and max-seq IDs** ensure health alerts don't flood downstream ticketing
- **Secret redaction** strips sensitive values from health output before logging or display

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **SSH** | Secure Shell | The transport protocol all Python tools use to reach nodes remotely |
| **SVG** | Scalable Vector Graphics | Lightweight visual format for the status dashboard rendered by `topology.py` |
| **RAM** | Random Access Memory | Monitored via `free -h` to detect memory pressure |
| **JSON** | JavaScript Object Notation | Format of `inventory.json`, the node registry |
| **CLI** | Command-Line Interface | How operators invoke Ansible playbooks and Python tools directly |
| **IaC** | Infrastructure as Code | Ansible playbooks live in `homelab-iac/`, version-controlled and repeatable |
| **API** | Application Programming Interface | The tool registry pattern in `topology.py` exposes tools as callable functions |
| **TLA** | Three-Letter Acronym | Short-form shorthand for technical terms (meta!) |

**Key Concepts:**

- **`changed_when: false`** — An Ansible directive that tells the engine a task is read-only, preventing it from being flagged as a "change" in idempotency reports.
- **`register`** — Ansible keyword that captures a task's stdout into a variable for later use.
- **`ThreadPoolExecutor`** — Python's standard library for running tasks concurrently across threads, enabling parallel SSH probes.
- **Tool Registry** — A dictionary mapping tool names to their callable functions, allowing `topology.py` to dynamically invoke health checks without hardcoding imports.
- **Stall Abort** — A watchdog pattern where a two-stage timeout (connect timeout + command timeout) prevents a single unresponsive node from blocking the entire health sweep.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 09:03 AM EST.*
