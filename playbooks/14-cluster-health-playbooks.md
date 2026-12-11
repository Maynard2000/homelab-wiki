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

### `cluster_health.py` (Python Tool)

The primary health-check aggregator. It runs SSH probes against every node in `inventory.json`, collecting disk, memory, and service status. Results are parsed into a structured map (`health_map`) via `parse_sections()` for downstream consumption by the SVG dashboard renderer and the `lab-runner` agent.

### `cluster_temps.py` (Python Tool)

Queries temperature sensors across all cluster nodes via SSH. Output is parsed into `temps_map` by `topology.py` and rendered into the cluster SVG dashboard. Useful for detecting thermal throttling or fan failures before they cause hardware damage.

### `check_docker.py` (Python Tool)

Checks the Docker service status and lists running containers on all cluster nodes. It uses a probe command that:

- Runs `systemctl is-active docker` to determine service state
- If active, runs `docker ps --format 'table ...'` to list containers
- Uses `ThreadPoolExecutor` for concurrent SSH execution across nodes
- Leverages `run_ssh` and `spool_text` from the internal `_exec` module

### `cluster_uptime.py` (Python Tool)

Collects uptime data from all nodes. Output is parsed line-by-line in `topology.py` (splitting on `:` to extract hostname and uptime value) and fed into the `uptime_map` for the dashboard.

### `audit_node.py` (Python Tool)

Performs a deep-dive audit of a single node. Used when a health check flags an issue — for example, when `sandbox` was found at 85% root filesystem usage, `audit_node` was invoked to investigate `/var` consumption and Docker image reclaimability.

### `discover_nodes.py` (Python Tool)

A LAN scanner that populates `inventory.json` with discovered nodes. If `inventory.json` is missing, the SVG renderer displays a notice requesting node discovery to initialize.

### `topology.py` (Aggregator / Renderer)

The central orchestration module that:

- Calls `cluster_temps`, `cluster_uptime`, and health tools via the `REGISTRY`
- Parses raw output into structured maps (`health_map`, `temps_map`, `uptime_map`)
- Renders an SVG dashboard (`render_svg()`) showing live cluster status
- Falls back gracefully when `inventory.json` is absent

---

## 3. How It Is Deployed and Wired Together

### Data Flow

```
inventory.json
      │
      ▼
┌─────────────────────────────────────┐
│  lab-runner tools (concurrent SSH)  │
│  cluster_health / temps / uptime /  │
│  check_docker / audit_node          │
└──────────────┬──────────────────────┘
               │ raw text output
               ▼
         topology.py
    parse_sections() / splitlines()
               │
               ▼
        render_svg()  ──►  Dashboard
```

### Deployment Model

- **Ansible playbook** (`cluster-health.yml`): Executed on-demand via `ansible-playbook`. Requires SSH access and the Ansible inventory to be configured. No persistent service — it is a manual or scheduled diagnostic tool.
- **Python tools** (`lab-runner/tools/`): Invoked by the `lab-runner` agent framework. Each tool registers itself with a `TOOL_NAME` and `TOOL_DESC`, making them callable by the AI agent or operator. They use `ThreadPoolExecutor` for parallel SSH execution across nodes.
- **`inventory.json`**: The single source of truth for node discovery. Must exist before any tool can operate. Populated by `discover_nodes.py`.
- **`topology.py`**: Acts as the glue layer, calling tools via `REGISTRY["tool_name"]["fn"]()` and aggregating results into renderable output.

### Key Design Decisions

- **No persistent monitoring daemon**: Health checks are pull-based and on-demand rather than push-based. This keeps the stack lightweight.
- **SSH-based probing**: All node communication uses SSH (no agent installation required on target nodes).
- **Graceful degradation**: Missing `inventory.json` produces a helpful SVG notice rather than a crash.
- **Concurrent execution**: `ThreadPoolExecutor` ensures health checks across multiple nodes complete in parallel, not sequentially.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **SSH** | Secure Shell | The protocol used for all remote node probing — no agents needed on targets |
| **RAM** | Random Access Memory | Checked via `free -h` to detect memory pressure before OOM kills occur |
| **SVG** | Scalable Vector Graphics | The dashboard output format — resolution-independent cluster status visualization |
| **JSON** | JavaScript Object Notation | Format of `inventory.json`, the node registry that all tools depend on |
| **LAN** | Local Area Network | The network scope that `discover_nodes.py` scans to populate inventory |
| **IaC** | Infrastructure as Code | Ansible playbooks live in `homelab-iac/`, treating infrastructure config as version-controlled code |
| **OOM** | Out of Memory | The failure mode that memory monitoring (`free -h`) helps prevent |
| **API** | Application Programming Interface | The `TOOL_NAME`/`TOOL_DESC` registration pattern exposes tools as callable interfaces |
| **DNS** | Domain Name System | Not directly used here, but node discovery via LAN scan avoids DNS dependency |
| **CPU** | Central Processing Unit | Temperature sensors (`cluster_temps.py`) monitor thermal state to prevent throttling |
| **YAML** | YAML Ain't Markup Language | The format of Ansible playbooks (`cluster-health.yml`) |
| **`changed_when: false`** | Ansible idiom | Marks a task as read-only — critical for ensuring health checks never mutate state |
| **`register`** | Ansible idiom | Captures command output into a variable for later use by `debug` or other tasks |
| **ThreadPoolExecutor** | Python stdlib class | Enables concurrent SSH probes across nodes instead of sequential execution

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 04:37 PM EST.*
