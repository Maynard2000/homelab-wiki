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

All tasks are marked `changed_when: false` — they are purely informational and never alter system state. Each command's output is captured via `register` and displayed with `debug`.

### `cluster_health.py` (Python Tool)

The main health aggregation tool. It SSHes into every node listed in `inventory.json`, runs health probes concurrently, and returns structured results. It is the primary entry point for the `lab-runner` health-checking workflow.

### `cluster_temps.py`

Collects temperature sensor readings from all cluster nodes via SSH. Results are parsed into a `temps_map` dictionary keyed by hostname, used by `topology.py` for SVG dashboard rendering.

### `check_docker.py`

Checks the Docker service status and lists running containers on all cluster nodes. It uses a probe command that:

- Queries `systemctl is-active docker` to determine service state
- If active, runs `docker ps` to list running containers in table format
- Uses `ThreadPoolExecutor` for concurrent SSH execution across nodes

### `cluster_uptime.py`

Gathers uptime data from all nodes. Output is parsed into a simple `host: value` map consumed by `topology.py`.

### `audit_node.py`

A deeper single-node audit tool. Used when a specific node needs investigation — for example, when `sandbox` was identified as a stalled worker with root filesystem at 85% utilization.

### `discover_nodes.py`

A LAN scanner that discovers new nodes on the network and populates `inventory.json`. If `inventory.json` is missing, `topology.py` renders a notice SVG prompting the operator to run node discovery.

### `topology.py` (Aggregator)

Combines outputs from `cluster_health`, `cluster_temps`, and `cluster_uptime` into a unified data structure (`health_map`, `temps_map`, `uptime_map`) and can render an SVG dashboard visualization.

---

## 3. How It Is Deployed and Wired Together

### Data Flow

```
inventory.json
      │
      ▼
┌─────────────────────────────────┐
│  lab-runner tools (concurrent) │
│  cluster_health / temps /      │
│  uptime / check_docker /       │
│  audit_node                    │
└───────────┬─────────────────────┘
            │ SSH to each node
            ▼
┌─────────────────────────────────┐
│  topology.py                    │
│  parse_sections() → maps        │
│  render_svg() → dashboard       │
└─────────────────────────────────┘
```

### Key Implementation Details

- **Concurrency**: Tools use `ThreadPoolExecutor` from Python's `concurrent.futures` to SSH into multiple nodes simultaneously rather than sequentially.
- **SSH Execution**: The shared `_exec.py` module provides `run_ssh()` and `spool_text()` helpers used by all SSH-based tools.
- **Inventory Source**: `inventory.json` in `~/lab-runner/` is the single source of truth for node addresses. It is populated by `discover_nodes.py` or manually maintained.
- **Output Parsing**: `topology.py` uses `parse_sections()` to convert raw multi-node output into structured dictionaries keyed by hostname.
- **Ansible Independence**: The `cluster-health.yml` playbook operates independently of `lab-runner` — it uses Ansible's own inventory and can be run ad-hoc without the Python tool suite.

### Recent Hardening (from commits)

- **2-stage stall abort**: The watchdog system now has a two-stage abort mechanism for stalled operations.
- **Ticket dedup and max-seq IDs**: Health-related ticketing now deduplicates alerts and uses sequential IDs to prevent collisions.
- **Secret redaction**: Sensitive data in health check outputs is redacted before logging or display.
- **4-phase state machine**: The harness now follows a PLAN → VALIDATE → EXECUTE → UPDATE_STATE pattern, ensuring health checks are validated before execution.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **SSH** | Secure Shell | The transport protocol all `lab-runner` tools use to reach nodes remotely |
| **RAM** | Random Access Memory | Monitored via `free -h` to detect memory pressure |
| **SVG** | Scalable Vector Graphics | `topology.py` renders dashboards as SVG for browser display |
| **JSON** | JavaScript Object Notation | Format of `inventory.json` — the node registry |
| **LAN** | Local Area Network | `discover_nodes.py` scans the LAN to find new nodes |
| **IaC** | Infrastructure as Code | Ansible playbooks like `cluster-health.yml` are part of the IaC repo |
| **RAM** | Random Access Memory | `free -h` checks memory/swap usage across all nodes |
| **TLA** | Three-Letter Acronym | This very section's naming convention |
| **RAM** | Random Access Memory | Core resource monitored in health checks |
| **CPU** | Central Processing Unit | Implied in uptime/health monitoring context |
| **RAM** | Random Access Memory | Checked via `free -h` in the Ansible playbook |

### Key Concepts

- **`changed_when: false`** — An Ansible directive that tells the engine a task is read-only. This prevents the playbook from reporting "changed" state for informational commands, keeping output clean and idempotent.
- **`register`** — An Ansible keyword that captures a task's output into a variable for later use (e.g., displaying results with `debug`).
- **`ThreadPoolExecutor`** — Python's standard library for running tasks concurrently across threads. Used here to SSH into multiple nodes in parallel rather than waiting for each one sequentially.
- **`parse_sections()`** — A custom parser in `topology.py` that splits raw multi-node command output into structured key-value maps, enabling programmatic consumption of health data.
- **Idempotent diagnostics** — All health checks are designed to be run repeatedly without side effects. They observe state but never modify it, making them safe for frequent automated execution.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 08:27 PM EST.*
