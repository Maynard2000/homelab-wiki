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

A straightforward diagnostic playbook that runs against **all hosts** in the Ansible inventory. It performs three checks and prints the results:

| Task | Command | Purpose |
|------|---------|---------|
| Check system uptime | `uptime` | How long each node has been running |
| Check disk usage | `df -h` | Filesystem capacity and free space |
| Check memory usage | `free -h` | RAM and swap consumption |

All tasks are marked `changed_when: false` — they are purely informational and never alter system state. Each command's output is captured via `register` and then displayed using the `debug` module. The playbook also sets `gather_facts: yes`, so Ansible collects OS-level facts (OS family, kernel, interfaces) before running the tasks.

### `cluster_health.py` (Python Tool)

The primary health-check tool in `lab-runner`. It SSHes into every node listed in `inventory.json` and runs a composite probe that returns:

- **Failed systemd units** — any service in a `failed` state
- **Disk usage** — root filesystem percentage and mount details
- **Memory pressure** — available RAM and swap utilization
- **Temperature sensors** — CPU/board thermal readings (via `sensors` command)

Results are parsed into a structured map (`health_map`) by `topology.py`'s `parse_sections()` function, which splits multi-section SSH output into per-host dictionaries.

### `cluster_temps.py` (Python Tool)

A dedicated temperature probe. It SSHes into each node and runs the `sensors` command (from `lm-sensors`). Output is parsed into `temps_map` by `topology.py`, giving per-node thermal data. This is useful for catching thermal throttling or fan failures before they cause crashes.

### `check_docker.py` (Python Tool)

Checks Docker health across the cluster using a two-part probe command:

1. **Service status** — runs `systemctl is-active docker` to confirm the Docker daemon is running.
2. **Container listing** — if Docker is active, runs `docker ps --format 'table ...'` to list all running containers with their names, status, and ports.

This tool uses `ThreadPoolExecutor` for concurrent SSH execution across all nodes, keeping wall-clock time low even on larger clusters.

### `cluster_uptime.py` (Python Tool)

SSHes into each node and retrieves uptime data. Output is parsed by `topology.py` into a simple `host: value` map (e.g., `sandbox: up 14 days, 3:22`). This helps identify recent reboots or crash-loops.

### `audit_node.py` (Python Tool)

A deeper, single-node audit tool. It performs a more thorough investigation of a specific node — useful when `cluster_health.py` flags a problem. For example, when `sandbox` was identified as a stalled worker with root filesystem at 85%, `audit_node` was invoked to drill into `/var` usage, Docker image reclaimable space, and container state.

### `discover_nodes.py` (Python Tool)

A LAN scanner that discovers new nodes on the network and populates `inventory.json`. If `inventory.json` does not exist, `topology.py`'s `render_svg()` function returns a notice SVG prompting the operator to run node discovery first.

### `topology.py` (Aggregator)

Not a standalone tool but the **orchestration layer** that ties the tools together. It:

- Calls `cluster_temps` and `cluster_uptime` from the `REGISTRY` of available tools
- Parses raw SSH output into structured maps (`health_map`, `temps_map`, `uptime_map`)
- Renders an SVG dashboard via `render_svg()` for visual cluster status

---

## 3. How It Is Deployed and Wired Together

### Data Flow

```
inventory.json
      │
      ▼
┌─────────────────────────────────┐
│  lab-runner tool registry       │
│  (REGISTRY dict of tool fns)    │
│                                 │
│  cluster_health ──► health_map  │
│  cluster_temps  ──► temps_map   │
│  cluster_uptime ──► uptime_map  │
│  check_docker   ──► docker info │
└──────────────┬──────────────────┘
               │
               ▼
         topology.py
         parse_sections()
         render_svg()
               │
               ▼
         SVG Dashboard /
         Operator Output
```

### Execution Model

- **SSH-based concurrency**: Tools like `check_docker.py` use Python's `concurrent.futures.ThreadPoolExecutor` to SSH into all nodes simultaneously. Each node gets its own thread, so a 5-node cluster completes in roughly the time of a single slowest node.
- **`run_ssh` and `spool_text`**: These are shared utilities from `lab-runner/tools/_exec.py` that handle SSH connection setup, command execution, and output capture. All SSH-based tools import from this module.
- **Tool registration**: Each tool defines `TOOL_NAME` and `TOOL_DESC` constants. These are registered in `lab-runner`'s tool registry, making them callable by the AI assistant or operator commands.

### Ansible vs. Python Tools

| Aspect | Ansible Playbook | Python Tools |
|--------|-----------------|--------------|
| Use case | Ad-hoc, manual checks | Programmatic, AI-callable |
| Concurrency | Sequential (default) | Threaded (ThreadPoolExecutor) |
| Output | Human-readable debug | Structured maps for parsing |
| Inventory | Ansible inventory | `inventory.json` |

### Recent Hardening

Per recent commits, the watchdog and ticket system now includes:

- **2-stage stall abort** — a more aggressive mechanism to detect and halt stalled operations
- **Ticket dedup** — prevents duplicate alert tickets for the same issue
- **Max-seq IDs** — ensures ticket IDs are monotonically increasing
- **Secret redaction** — sensitive data is scrubbed from tool output before logging

The harness also now uses a **4-phase state machine** (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`) for all mutating operations, ensuring safety invariants are checked before any state change occurs.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **SSH** | Secure Shell | The transport protocol used by all `lab-runner` tools to execute commands on remote nodes. Every health check depends on SSH connectivity. |
| **RAM** | Random Access Memory | Monitored by `free -h` in both the Ansible playbook and `

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 07:51 AM EST.*
