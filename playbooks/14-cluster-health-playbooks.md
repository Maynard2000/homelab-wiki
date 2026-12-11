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

All tasks are marked `changed_when: false` — they are purely informational and never alter system state. Each command's output is captured via `register` and displayed using the `debug` module.

### `cluster_health.py` (Python Tool)

The primary health-check tool in `lab-runner`. It runs SSH probes against every node listed in `inventory.json` and returns structured health data. The results are parsed into a `health_map` dictionary keyed by hostname, making it easy to spot anomalies across the cluster.

### `cluster_temps.py` (Python Tool)

Collects temperature sensor readings from all cluster nodes via SSH. Results are parsed into a `temps_map` dictionary. This is critical for detecting thermal throttling or fan failures on the physical hardware.

### `cluster_uptime.py` (Python Tool)

Gathers uptime data from each node. The output is parsed line-by-line into an `uptime_map` dictionary (split on `:` to separate hostname from value). This provides a quick view of which nodes have recently rebooted or are still stable.

### `check_docker.py` (Python Tool)

Checks the Docker service status and lists running containers on all cluster nodes. Key behaviors:

- **Role-aware**: Nodes with `"docker": false` in `inventory.json` are skipped entirely — no SSH connection is attempted.
- **Probe command**: Runs `systemctl is-active docker` to check service state, then if active, runs `docker ps` with a formatted table output showing container ID, name, image, and status.
- **Concurrency**: Uses `ThreadPoolExecutor` for parallel SSH execution across nodes.
- **Timeouts**: 8-second command timeout, 3-second connect timeout per node.

### `audit_node.py` (Python Tool)

Performs a deeper audit of a single node — typically used for troubleshooting specific issues rather than cluster-wide sweeps.

### `discover_nodes.py` (Python Tool)

A LAN scanner that discovers new nodes on the network and populates `inventory.json`. This is the bootstrap tool — without it, other tools have no node list to work with.

---

## 3. How It Is Deployed and Wired Together

### Data Flow Architecture

```
inventory.json ──► lab-runner tools (SSH probes)
                        │
                        ▼
                   topology.py ──► render_svg()
                        │
                        ▼
                   Health Dashboard (SVG)
```

1. **`inventory.json`** is the single source of truth for node discovery. Each entry contains `hostname`, `ip`, and role flags like `docker`.
2. **Individual tools** (`cluster_health.py`, `cluster_temps.py`, `cluster_uptime.py`, `check_docker.py`) each SSH into nodes and return raw text output.
3. **`topology.py`** orchestrates the tools via a `REGISTRY` dictionary, calling each tool's function and parsing results into structured maps (`health_map`, `temps_map`, `uptime_map`).
4. **`render_svg()`** generates an SVG dashboard from the collected data. If `inventory.json` is missing, it renders a warning message instead.

### Ansible vs. Python Tools

| Aspect | Ansible Playbook | Python Tools |
|--------|-----------------|--------------|
| Use case | Ad-hoc manual checks | Automated/programmatic |
| Concurrency | Sequential (default) | ThreadPoolExecutor |
| Output | Human-readable text | Structured dicts/SVG |
| Inventory | `inventory.ini` | `inventory.json` |

### SSH Execution Layer

All Python tools share a common `_exec` module providing `run_ssh()` and `spool_text()`. This standardizes connection handling, timeouts, and output capture across every probe tool.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **SSH** | Secure Shell | The transport protocol used by all Python tools to remotely execute commands on cluster nodes |
| **SVG** | Scalable Vector Graphics | The output format for the health dashboard rendered by `topology.py` |
| **RAM** | Random Access Memory | Monitored via `free -h` to detect memory pressure before OOM kills occur |
| **OOM** | Out of Memory | The failure state that memory monitoring aims to prevent |
| **JSON** | JavaScript Object Notation | The format of `inventory.json`, the node registry that all tools depend on |
| **IaC** | Infrastructure as Code | The Ansible playbook lives in `homelab-iac/`, treating infrastructure checks as version-controlled code |
| **LAN** | Local Area Network | The network scope that `discover_nodes.py` scans to find new nodes |
| **API** | Application Programming Interface | The `REGISTRY` pattern in `topology.py` acts as an internal API, mapping tool names to callable functions |

**Key Concept — Role-Aware Probing**: Not every node runs every service. The `docker` flag in `inventory.json` lets `check_docker.py` skip nodes that don't run containers, avoiding false-positive alerts and wasted SSH connections. This pattern of conditional probing based on node roles is fundamental to scaling monitoring in heterogeneous clusters.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 05:19 AM EST.*
