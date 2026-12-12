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

All tasks are marked `changed_when: false` — they are purely informational and never alter node state. The playbook also sets `gather_facts: yes`, so Ansible collects OS, kernel, and network facts before running the diagnostic commands.

### `cluster_health.py` (Python Tool)

The primary health probe. It SSHes into every node listed in `inventory.json` and collects disk usage, memory stats, failed systemd units, and general system vitals. It uses a shared `_exec` helper module (`run_ssh`, `spool_text`) for concurrent SSH execution via `ThreadPoolExecutor`. The output is parsed into structured sections by `topology.py`.

### `cluster_temps.py` (Python Tool)

Reads hardware temperature sensors from each node (typically via `sensors` or `/sys/class/thermal/`). Output is parsed into a per-host temperature map consumed by the topology renderer.

### `check_docker.py` (Python Tool)

Checks whether the Docker daemon is active on each node (`systemctl is-active docker`) and, if running, lists all containers with their status. Uses the same concurrent SSH pattern as `cluster_health.py`.

### `cluster_uptime.py` (Python Tool)

Collects uptime strings from all nodes. Output is parsed by `topology.py` into a simple `host: value` map.

### `audit_node.py` (Python Tool)

A deeper single-node audit tool. Used for targeted investigation when a health check flags an issue (e.g., disk pressure on a specific node).

### `discover_nodes.py` (Python Tool)

A LAN scanner that populates `inventory.json` by discovering live nodes on the network. This bootstraps the inventory for all other tools.

### `topology.py` (Aggregator & Renderer)

The central aggregator. It:

1. Calls registered tools (`cluster_health`, `cluster_temps`, `cluster_uptime`) via a `REGISTRY` dictionary
2. Parses raw output into structured maps (`health_map`, `temps_map`, `uptime_map`)
3. Renders an SVG topology diagram showing live cluster state

If `inventory.json` is missing, it returns a placeholder SVG prompting the operator to run node discovery first.

---

## 3. How It Is Deployed & Wired Together

### Data Flow

```
inventory.json
      │
      ▼
┌─────────────────────────────────────┐
│  topology.py (orchestrator)         │
│                                     │
│  REGISTRY["cluster_health"]  ──► SSH to all nodes
│  REGISTRY["cluster_temps"]   ──► SSH to all nodes
│  REGISTRY["cluster_uptime"]  ──► SSH to all nodes
│                                     │
│  parse_sections() → structured maps │
│  render_svg()     → visual output   │
└─────────────────────────────────────┘
```

### Execution Model

- **Transport:** All Python tools use SSH (via the shared `_exec` module) with `ThreadPoolExecutor` for concurrent fan-out across nodes.
- **Inventory source:** `inventory.json` in `~/lab-runner/` — populated by `discover_nodes.py` or maintained manually.
- **Ansible path:** `cluster-health.yml` runs independently via `ansible-playbook` against the Ansible inventory (separate from `inventory.json`).
- **No persistent daemons:** These are on-demand tools, not long-running services. No systemd units or cron jobs are involved — the operator or `lab-runner` invokes them as needed.

### Recent Hardening (from commits)

- **2-stage stall abort** in the watchdog system prevents hung health checks from blocking the pipeline.
- **Ticket dedup and max-seq IDs** ensure that repeated health failures don't generate duplicate alert tickets.
- **Secret redaction** strips sensitive data from health check output before logging or display.
- **4-phase state machine** (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`) governs how `lab-runner` processes health check requests, ensuring validation before any SSH execution.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **SSH** | Secure Shell | The transport protocol all Python tools use to reach nodes concurrently |
| **SVG** | Scalable Vector Graphics | The visual output format `topology.py` renders for cluster state |
| **JSON** | JavaScript Object Notation | Format of `inventory.json` — the node list all tools consume |
| **RAM** | Random Access Memory | Monitored by `free -h` in both Ansible and Python tools |
| **LAN** | Local Area Network | `discover_nodes.py` scans the LAN to populate inventory |
| **IaC** | Infrastructure as Code | The Ansible playbook lives in `homelab-iac/`, treating infra config as code |
| **TTL** | Time To Live | Relevant in LAN scanning — packets with expired TTL indicate unreachable hosts |
| **OOM** | Out of Memory | Memory pressure checks (`free -h`) help detect OOM risk before crashes |
| **systemd** | System Daemon | Linux init system; `check_docker.py` queries `systemctl is-active` for service state |
| **ThreadPoolExecutor** | (Python stdlib) | Enables concurrent SSH fan-out — checks all nodes in parallel, not sequentially |
| **REGISTRY** | (design pattern) | Dictionary mapping tool names to functions — allows `topology.py` to compose tools dynamically |
| **parse_sections** | (utility function) | Converts raw multi-host SSH output into structured per-host dictionaries |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 03:22 PM EST.*
