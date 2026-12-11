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

All tasks are marked `changed_when: false` — they are purely informational and never alter system state. Each command's output is captured via `register` and displayed through `debug` tasks.

### `check_docker.py` (Python Tool)

Checks the status of the Docker service and lists running containers on all cluster nodes. It uses a `ThreadPoolExecutor` to probe nodes **concurrently** over SSH. Key behaviors:

- Runs `systemctl is-active docker` to determine if Docker is running.
- If active, executes `docker ps` with a formatted table output (ID, Names, Image, Status).
- Respects a `docker` boolean flag in `inventory.json` — nodes marked `docker: false` are skipped gracefully.
- Uses a short SSH timeout (8s) with a 3-second connect timeout to avoid hanging on unreachable nodes.

### `cluster_temps.py` (Python Tool)

Probes temperature sensors across cluster nodes via SSH. Results are parsed into a structured map keyed by hostname.

### `cluster_uptime.py` (Python Tool)

Collects uptime data from all nodes. Output is parsed into a simple `hostname: value` map for programmatic consumption.

### `topology.py` (Orchestrator)

The `topology.py` module ties the tools together. It:

1. Calls registered tool functions (`cluster_temps`, `cluster_uptime`, etc.) from a `REGISTRY`.
2. Parses raw output into structured maps (`health_map`, `temps_map`, `uptime_map`).
3. Renders an **SVG dashboard** (`render_svg()`) that visualizes cluster state — or displays a notice if `inventory.json` is missing.

### `discover_nodes.py` (LAN Scanner)

Scans the local network to discover new nodes and populate `inventory.json`. This is the bootstrap step — without it, the topology renderer has no node data to work with.

---

## 3. How It Is Deployed and Wired Together

### Data Flow

```
discover_nodes.py → inventory.json → lab-runner tools (SSH) → topology.py → SVG dashboard
```

1. **Discovery**: `discover_nodes.py` scans the LAN and writes discovered hosts into `inventory.json`.
2. **Tool Execution**: Each tool (`check_docker`, `cluster_temps`, `cluster_uptime`) reads `inventory.json`, SSHes into each node, and returns raw text output.
3. **Aggregation**: `topology.py` calls tools via the `REGISTRY`, parses their output into structured dictionaries, and renders a unified SVG view.
4. **Ansible Path**: Independently, `cluster-health.yml` can be run via `ansible-playbook` for a quick manual check without the Python stack.

### SSH Execution Model

All Python tools use a shared `_exec` module providing:

- `run_ssh(ip, command, timeout, connect_timeout, tag)` — executes a remote command over SSH with configurable timeouts.
- `spool_text` — captures and buffers output.

This ensures consistent, non-blocking remote execution across the fleet.

### Concurrency

`check_docker.py` demonstrates the pattern: a `ThreadPoolExecutor` fans out SSH probes to all nodes simultaneously, then collects results. This keeps total probe time close to the single-node timeout rather than scaling linearly with node count.

### Ansible vs. Python Tools

| Aspect | Ansible Playbook | Python Tools |
|--------|-----------------|--------------|
| Use case | Manual, ad-hoc checks | Automated, programmatic |
| Concurrency | Default Ansible forks | ThreadPoolExecutor |
| Output | Human-readable debug | Structured maps + SVG |
| Inventory | `inventory.ini` | `inventory.json` |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **SSH** | Secure Shell | The transport protocol all Python tools use to execute commands remotely on cluster nodes without installing agents. |
| **SVG** | Scalable Vector Graphics | The output format for the topology dashboard — resolution-independent, embeddable in browsers. |
| **RAM** | Random Access Memory | `free -h` reports RAM/swap usage; memory pressure is a key health indicator. |
| **IaC** | Infrastructure as Code | The Ansible playbook lives in `homelab-iac/`, treating cluster checks as version-controlled, repeatable code. |
| **LAN** | Local Area Network | `discover_nodes.py` scans the LAN to find nodes — the homelab is a flat local network. |
| **JSON** | JavaScript Object Notation | `inventory.json` is the machine-readable node registry consumed by all Python tools. |
| **API** | Application Programming Interface | The `REGISTRY` pattern in `topology.py` acts as an internal API, decoupling tool registration from orchestration. |
| **ThreadPoolExecutor** | (Python stdlib) | Enables concurrent SSH probes across nodes — critical for keeping health checks fast as the cluster grows. |
| **systemd** | System Daemon | `systemctl is-active docker` queries systemd to check if the Docker service is running. |
| **Docker** | (Container platform) | `check_docker.py` verifies Docker is active and lists containers — container health is part of node health. |
| **Playbook** | (Ansible concept) | A YAML file defining a sequence of tasks to run on target hosts — here, a read-only diagnostic routine. |
| **Register** | (Ansible keyword) | Captures a task's output into a variable for later use (e.g., displaying `uptime.stdout`). |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 12:51 PM EST.*
