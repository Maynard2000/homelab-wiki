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

All tasks are marked `changed_when: false` — they are purely informational and never alter system state. Each command's output is captured via `register` and then displayed using the `debug` module. The playbook also sets `gather_facts: yes`, so Ansible collects OS-level facts (kernel version, OS family, etc.) before running the diagnostic tasks.

### `cluster_health.py` (Python Tool)

The primary health-check tool in `lab-runner`. It runs SSH commands against all nodes concurrently and returns structured health data. It is registered in the tool registry under the name `cluster_health` and is callable by the lab-runner harness.

### `cluster_temps.py` (Python Tool)

Reads temperature sensor data from all cluster nodes via SSH. Its output is parsed by `topology.py` into a `temps_map` dictionary keyed by hostname, giving the operator a thermal overview of every machine.

### `check_docker.py` (Python Tool)

Checks the Docker service status and lists running containers on all cluster nodes. It uses a probe command that:

- Runs `systemctl is-active docker` to determine if the Docker daemon is active.
- If active, runs `docker ps` to list running containers.

It uses `ThreadPoolExecutor` for concurrent SSH execution across nodes and spools results via `spool_text` from the shared `_exec` helper.

### `cluster_uptime.py` (Python Tool)

Collects uptime data from all nodes. Its output is parsed in `topology.py` by splitting on `:` to build an `uptime_map` dictionary mapping each hostname to its uptime string.

### `audit_node.py` (Python Tool)

A deeper single-node audit tool. It can be invoked with a specific `hostname` parameter (e.g., `audit_node(hostname='sandbox')`) to perform a detailed investigation of one node — useful when a health check flags an issue.

### `discover_nodes.py` (Python Tool)

A LAN scanner that discovers nodes on the network and populates `inventory.json`. This is the bootstrap tool — without it, other tools have no node list to target.

### `inventory.json` (Node Inventory)

The central JSON file at `~/lab-runner/inventory.json` that lists all known cluster nodes. If this file is missing, `topology.py`'s `render_svg()` function returns a notice SVG prompting the operator to run node discovery first.

---

## 3. How It Is Deployed and Wired Together

### Data Flow Architecture

The tools feed into `topology.py`, which acts as the aggregation and rendering layer:

1. **Tool Registry Lookup**: `topology.py` checks the `REGISTRY` dictionary for registered tools (`cluster_health`, `cluster_temps`, `cluster_uptime`).
2. **Concurrent Execution**: Each tool runs SSH commands across all nodes using `ThreadPoolExecutor` for parallelism.
3. **Output Parsing**: Raw SSH output is parsed into structured dictionaries:
   - `health_map` — parsed from `cluster_health` output via `parse_sections()`
   - `temps_map` — parsed from `cluster_temps` output via `parse_sections()`
   - `uptime_map` — parsed from `cluster_uptime` output by splitting on `:`
4. **SVG Rendering**: `render_svg()` reads `inventory.json` and produces an SVG dashboard. If no inventory exists, it returns a warning SVG.

### Shared Infrastructure

All Python tools share common helpers from `lab-runner/tools/_exec.py`:

- **`run_ssh`** — executes a command on a remote node over SSH
- **`spool_text`** — collects and buffers output text

### Ansible vs. Python Tools

| Aspect | Ansible Playbook | Python Tools |
|--------|-----------------|--------------|
| Use case | Ad-hoc, manual checks | Programmatic, automated |
| Concurrency | Sequential per host | `ThreadPoolExecutor` |
| Output | Human-readable debug | Structured dicts, SVG |
| Trigger | Manual `ansible-playbook` | Lab-runner harness |

### Recent Hardening

Recent commits have improved the monitoring stack:

- **2-stage stall abort** in the watchdog system prevents runaway health checks.
- **Ticket dedup and max-seq IDs** ensure that health alerts don't create duplicate tickets.
- **Secret redaction** prevents sensitive data from leaking into health check output or logs.
- The harness now uses a **4-phase state machine** (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`) for all tool invocations, including health checks.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **SSH** | Secure Shell | Protocol used by all Python tools to execute commands on remote nodes securely |
| **RAM** | Random Access Memory | Monitored via `free -h` to detect memory pressure on nodes |
| **SVG** | Scalable Vector Graphics | Format used by `render_svg()` to produce the visual cluster dashboard |
| **JSON** | JavaScript Object Notation | Format of `inventory.json`, the node list that all tools depend on |
| **LAN** | Local Area Network | The network that `discover_nodes.py` scans to find cluster nodes |
| **IaC** | Infrastructure as Code | Ansible playbooks live in `homelab-iac/`, treating infrastructure config as version-controlled code |
| **API** | Application Programming Interface | The tool registry pattern exposes each tool as a callable function the harness can invoke |
| **TTL** | Time To Live | Relevant in ticket/alert systems — dedup logic prevents stale alerts from persisting |
| **OOM** | Out Of Memory | A critical failure mode that memory monitoring (`free -h`) helps detect before it crashes services |
| **State Machine** | PLAN→VALIDATE→EXECUTE→UPDATE_STATE | The 4-phase harness pattern ensuring health checks are validated before execution |
| **`changed_when: false`** | Ansible directive | Tells Ansible a task is read-only, preventing it from marking the run as "changed" |
| **`gather_facts`** | Ansible directive | Controls whether Ansible collects system information before running tasks |
| **`ThreadPoolExecutor`** | Python concurrency primitive | Enables parallel SSH execution across all nodes instead of checking them one-by-one |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 12:16 AM EST.*
