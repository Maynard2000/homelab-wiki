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

All tasks are marked `changed_when: false` — they are purely informational and never alter system state. Each command's output is captured via `register` and then displayed using the `debug` module.

### `cluster_health.py` (Aggregated Health Tool)

The primary health probe. It SSHes into every node listed in `inventory.json` and collects:

- **Failed systemd units** — any service in a `failed` state
- **Disk usage** — root filesystem percentage
- **Memory pressure** — available RAM and swap

Results are parsed into a structured map (`health_map`) keyed by hostname, ready for rendering or alerting.

### `cluster_temps.py` (Temperature Probe)

SSHes into each node and reads hardware temperature sensors (typically via `sensors` or `/sys/class/thermal/`). Output is parsed into `temps_map` — a dictionary of hostname → temperature readings. Useful for spotting thermal throttling or fan failures.

### `cluster_uptime.py` (Uptime Probe)

Collects uptime strings from all nodes via SSH. The output is parsed line-by-line into `uptime_map` (hostname → uptime value). This helps identify recent reboots or crash-loops.

### `check_docker.py` (Docker Status Probe)

Uses a shell probe command that:

1. Checks if the Docker daemon is active via `systemctl is-active docker`
2. If active, runs `docker ps --format 'table ...'` to list running containers

Results are collected concurrently across all nodes using `ThreadPoolExecutor` and SSH via the shared `_exec.run_ssh` helper.

### `audit_node.py` (Deep Node Audit)

A targeted, single-node deep-dive tool. When a specific node is flagged (e.g., `sandbox` showing 85% root filesystem usage), this tool performs a more granular audit — identifying what's consuming space, whether containers are running, and whether services have crashed.

### `discover_nodes.py` (LAN Scanner)

Scans the local network to discover new nodes and populate `inventory.json`. This is the bootstrap tool — without it, `inventory.json` doesn't exist and other tools return a notice SVG.

### `topology.py` (Aggregator & Renderer)

The orchestration layer that ties all probes together:

- Calls `cluster_health`, `cluster_temps`, and `cluster_uptime` from the tool registry
- Parses each tool's raw output into structured maps
- Returns a combined dictionary: `{"health": ..., "temps": ..., "uptime": ...}`
- Can render an **SVG status dashboard** (`render_svg()`) — if `inventory.json` is missing, it outputs a yellow warning notice instead

---

## 3. How It's Deployed & Wired Together

### Data Flow

```
inventory.json
      │
      ▼
┌─────────────────────────────────────┐
│  lab-runner tool registry           │
│                                     │
│  cluster_health ──► health_map      │
│  cluster_temps  ──► temps_map      │
│  cluster_uptime ──► uptime_map     │
│  check_docker   ──► docker status  │
│  audit_node     ──► deep audit     │
└─────────────────────────────────────┘
      │
      ▼
  topology.py ──► combined dict / SVG render
```

### SSH-Based Execution

All Python tools use a shared `_exec` module providing:

- `run_ssh()` — executes a remote command over SSH on a target node
- `spool_text()` — collects and buffers output

Concurrency is handled via `concurrent.futures.ThreadPoolExecutor`, allowing parallel probes across all nodes simultaneously.

### Ansible Execution

The `cluster-health.yml` playbook is invoked manually or via the lab-runner harness. It uses `gather_facts: yes` to collect Ansible facts, then runs its three diagnostic commands against every host in the inventory.

### Inventory Dependency

`inventory.json` is the single source of truth for node lists. It's created by `discover_nodes.py` and consumed by all other tools. If it's absent, tools gracefully degrade (e.g., `render_svg()` returns a warning notice).

### Recent Hardening (from commits)

- **Ticket dedup and max-seq IDs** — the watchdog system now deduplicates alerts and uses sequential IDs to prevent duplicate ticket creation
- **Secret redaction** — tool output is scrubbed of sensitive data before display
- **2-stage stall abort** — the watchdog uses a two-phase approach to detect and abort stalled operations

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **SSH** | Secure Shell | The transport protocol all Python tools use to execute commands remotely on cluster nodes |
| **RAM** | Random Access Memory | Monitored via `free -h` to detect memory pressure or OOM risk |
| **SVG** | Scalable Vector Graphics | The output format for the rendered status dashboard from `topology.py` |
| **JSON** | JavaScript Object Notation | Format of `inventory.json` and structured data exchanged between tools |
| **LAN** | Local Area Network | The network `discover_nodes.py` scans to find cluster nodes |
| **IaC** | Infrastructure as Code | Ansible playbooks like `cluster-health.yml` are part of the IaC approach — infrastructure managed through declarative code |
| **OOM** | Out of Memory | A condition where the system exhausts RAM; memory monitoring helps predict this |
| **TTL** | Time To Live | Relevant in network discovery — packets with expired TTL don't reach distant hosts, limiting scan scope |
| **systemd** | System Daemon | The init system on Linux; `systemctl is-active` checks service states |
| **Docker** | Docker (container platform) | Container runtime monitored on each node via `check_docker.py` |
| **ThreadPoolExecutor** | (Python stdlib) | Enables concurrent SSH probes across multiple nodes simultaneously |
| **Registry** | (Tool Registry pattern) | A dictionary mapping tool names to their callable functions, used by `topology.py` to invoke probes |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 04:06 AM EST.*
