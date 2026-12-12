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
| `topology.py` | `lab-runner/` | Aggregator & SVG renderer |

---

## 2. What Each Service / Component Does

### `cluster-health.yml` (Ansible Playbook)

A straightforward diagnostic playbook that runs against **all hosts** in the Ansible inventory. It performs three checks and prints the results:

| Task | Command | Purpose |
|------|---------|---------|
| Check system uptime | `uptime` | How long each node has been running |
| Check disk usage | `df -h` | Filesystem capacity and free space |
| Check memory usage | `free -h` | RAM and swap consumption |

All tasks are marked `changed_when: false` — they are purely informational and never alter system state. Each command's output is captured via `register` and displayed using the `debug` module. The playbook also sets `gather_facts: yes`, so Ansible collects OS and hardware facts before running the tasks.

### `cluster_health.py` (Python Tool)

The primary health-check tool in `lab-runner`. It SSHes into every node listed in `inventory.json` and collects a structured health report. The output is parsed into sections by `topology.py`'s `parse_sections()` helper, producing a `health_map` dictionary keyed by hostname.

### `cluster_temps.py` (Python Tool)

Collects temperature sensor readings from all cluster nodes via SSH. Results are parsed into a `temps_map` dictionary by `topology.py`, giving per-node thermal data.

### `cluster_uptime.py` (Python Tool)

Gathers uptime strings from every node. `topology.py` parses the raw output line-by-line, splitting on `:` to build an `uptime_map` of `hostname → uptime string`.

### `check_docker.py` (Python Tool)

Checks the Docker service status and lists running containers on all cluster nodes. It uses a probe command that:

1. Runs `systemctl is-active docker` to determine if the Docker daemon is active.
2. If active, runs `docker ps --format 'table ...'` to list running containers.

It leverages `ThreadPoolExecutor` for concurrent SSH execution across nodes, using the shared `_exec` module's `run_ssh` and `spool_text` helpers.

### `audit_node.py` (Python Tool)

Performs a deeper, single-node audit. Accepts a `hostname` argument and runs a battery of diagnostic commands on that specific node. Useful for investigating a flagged node (e.g., disk pressure, stalled services).

### `discover_nodes.py` (Python Tool)

A LAN scanner that discovers live nodes on the network and populates `inventory.json`. This is the bootstrap tool — without it, `inventory.json` won't exist and downstream tools (including `topology.py`'s SVG renderer) will return a notice: *"No inventory.json found. Request node discovery to initialize."*

### `topology.py` (Aggregator & Renderer)

The glue layer that ties the tools together. It:

- Calls registered tools (`cluster_temps`, `cluster_uptime`, `cluster_health`) from a `REGISTRY` dictionary.
- Parses their raw output into structured maps (`health_map`, `temps_map`, `uptime_map`).
- Renders an **SVG status dashboard** via `render_svg()`, reading from `inventory.json` for node metadata.

---

## 3. How It Is Deployed and Wired Together

### Data Flow

```
discover_nodes.py  ──writes──▶  inventory.json
                                      │
                                      ▼
        ┌───────────────────────────────────────┐
        │  topology.py  (aggregator)            │
        │                                       │
        │  REGISTRY["cluster_health"]  ──SSH──▶ │  all nodes
        │  REGISTRY["cluster_temps"]   ──SSH──▶ │  all nodes
        │  REGISTRY["cluster_uptime"]  ──SSH──▶ │  all nodes
        │                                       │
        │  parse_sections() → health_map        │
        │  parse_sections() → temps_map         │
        │  split(":")       → uptime_map        │
        │                                       │
        │  render_svg() → SVG dashboard         │
        └───────────────────────────────────────┘
```

### SSH-Based Execution Model

All Python tools use the shared `_exec` module (`lab-runner/tools/_exec.py`) which provides:

- **`run_ssh()`** — establishes an SSH connection to a target node and executes a command.
- **`spool_text()`** — collects and buffers command output.

Concurrency is achieved via `concurrent.futures.ThreadPoolExecutor`, allowing parallel SSH sessions to all nodes simultaneously rather than sequential polling.

### Ansible vs. Python Tools

| Aspect | Ansible (`cluster-health.yml`) | Python (`lab-runner/tools/`) |
|--------|-------------------------------|------------------------------|
| Use case | Ad-hoc, manual diagnostics | Programmatic, automated |
| Concurrency | Sequential (default) | Threaded (ThreadPoolExecutor) |
| Output | Human-readable debug text | Structured dicts, SVG |
| Inventory | Ansible hosts file | `inventory.json` |
| Extensibility | Add YAML tasks | Add tools to `REGISTRY` |

### Recent Hardening Changes

Per recent commits, the tool suite has received several improvements:

- **2-stage stall abort** in the watchdog system — prevents hung health checks from blocking the pipeline.
- **Ticket dedup and max-seq IDs** — health findings that generate tickets are now deduplicated, and ticket IDs use sequential numbering to avoid collisions.
- **Secret redaction** — sensitive data in health check output is automatically redacted before logging or display.
- **4-phase state machine** (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`) — the harness that orchestrates tool execution now follows a strict state machine, improving reliability and auditability.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **SSH** | Secure Shell | The transport protocol all Python tools use to remotely execute commands on cluster nodes. |
| **SVG** | Scalable Vector Graphics | The output format of `topology.py`'s dashboard — resolution-independent and embeddable in browsers. |
| **RAM** | Random Access Memory | Monitored by `free -h` in the Ansible playbook and health tools to detect memory pressure. |
| **LAN** | Local Area Network | `discover_nodes.py` scans the LAN to find and register cluster nodes. |
| **JSON** | JavaScript Object Notation | The format of `inventory.json`, the node registry that all tools depend on. |
| **IaC** | Infrastructure as Code | Ansible playbooks like `cluster-health.yml` are part of

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 11:36 AM EST.*
