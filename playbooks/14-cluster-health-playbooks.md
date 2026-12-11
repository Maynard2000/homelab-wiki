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

All tasks are marked `changed_when: false` — they are purely informational and never alter system state. Each task registers its output and then uses the `debug` module to display it, making the playbook a clean, read-only diagnostic sweep.

### `cluster_health.py` (Python Tool)

The primary health aggregation tool. It SSHes into every node listed in `inventory.json` and collects a structured health report. The output is parsed into a `health_map` dictionary keyed by hostname, giving the operator a single consolidated view of cluster-wide status.

### `cluster_temps.py` (Python Tool)

Collects temperature sensor readings from each node via SSH. Results are parsed into a `temps_map` dictionary, enabling the operator to spot thermal issues before they cause throttling or hardware damage.

### `cluster_uptime.py` (Python Tool)

Gathers uptime data from all nodes. The raw output is parsed line-by-line into an `uptime_map` dictionary (`hostname: uptime_string`), providing a quick glance at which nodes have recently rebooted or have been running longest.

### `check_docker.py` (Python Tool)

Checks the Docker service status and lists running containers on all cluster nodes. Key behaviors:

- **Role-aware**: Nodes with `"docker": false` in `inventory.json` are skipped automatically.
- **Probe command**: Runs `systemctl is-active docker` to check service state, then `docker ps` with a formatted table (ID, Names, Image, Status) if active.
- **Concurrency**: Uses `ThreadPoolExecutor` to SSH into all nodes in parallel, keeping total runtime low.
- **Timeouts**: 8-second command timeout, 3-second connect timeout per node.

### `audit_node.py` (Python Tool)

Performs a deeper audit of individual nodes, checking for failed services, disk pressure, and other diagnostic signals.

### `discover_nodes.py` (Python Tool)

A LAN scanner that discovers new nodes on the network and populates `inventory.json`. This is the bootstrap tool — without it, the inventory is empty and other tools have no targets.

### `inventory.json` (Node Inventory)

The central JSON file at `~/lab-runner/inventory.json` that maps every cluster node by hostname, IP address, and role flags (e.g., `docker: true/false`). All Python tools read from this file to determine which nodes to probe.

---

## 3. How It Is Deployed and Wired Together

### Data Flow Architecture

```
inventory.json
      │
      ▼
┌─────────────────────────────────────┐
│  lab-runner/tools/ (Python suite)   │
│                                     │
│  discover_nodes.py ──► inventory    │
│  cluster_health.py ──► health_map   │
│  cluster_temps.py ───► temps_map    │
│  cluster_uptime.py ──► uptime_map   │
│  check_docker.py ────► docker status│
│  audit_node.py ──────► audit report │
└─────────────────────────────────────┘
      │
      ▼
  topology.py (aggregation layer)
      │
      ▼
  render_svg() ──► visual dashboard
```

### `topology.py` — The Aggregation Layer

`topology.py` is the orchestrator that ties the individual tools together. It:

1. **Checks for `inventory.json`** — if missing, it renders a warning SVG prompting the operator to run node discovery first.
2. **Calls registered tools** — it invokes `cluster_temps` and `cluster_uptime` (and others) from a `REGISTRY` dictionary, collecting raw output strings.
3. **Parses and merges** — raw output is parsed into structured maps (`health_map`, `temps_map`, `uptime_map`) using `parse_sections()` and simple line-splitting logic.
4. **Renders SVG** — the `render_svg()` function produces an SVG dashboard visualizing cluster state, suitable for embedding in web UIs or static reports.

### Ansible vs. Python: When to Use Which

| Aspect | Ansible Playbook | Python Tools |
|--------|-----------------|--------------|
| Use case | Quick ad-hoc check | Programmatic / automated |
| Concurrency | Sequential per host | `ThreadPoolExecutor` (parallel) |
| Output | Human-readable debug | Structured dicts + SVG |
| Inventory | `inventory.ini` | `inventory.json` |
| Role awareness | None (runs on all) | Yes (skips non-Docker nodes, etc.) |

### SSH-Based Execution

All Python tools use a shared `_exec` module providing `run_ssh()` and `spool_text()` helpers. Each tool constructs a shell probe command, sends it over SSH to each node's IP from `inventory.json`, and captures stdout. The `tag` parameter (e.g., `chk_docker_{host}`) enables logging and traceability.

### Deployment

- **Ansible playbook**: Lives in `homelab-iac/playbooks/` and is invoked manually via `ansible-playbook cluster-health.yml`. No systemd unit or cron — it is on-demand.
- **Python tools**: Invoked programmatically by `lab-runner` or the operator. They are not standalone daemons; they run, collect data, and exit. The `topology.py` aggregation layer can be called to produce dashboards on demand.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **SSH** | Secure Shell | The transport protocol all Python tools use to remotely execute commands on cluster nodes. Without SSH access configured, no telemetry flows. |
| **RAM** | Random Access Memory | `free -h` checks RAM and swap usage — a key early-warning signal for memory pressure before OOM kills occur. |
| **SVG** | Scalable Vector Graphics | The output format of `render_svg()` — a resolution-independent image format ideal for dashboards that scale across screen sizes. |
| **JSON** | JavaScript Object Notation | The format of `inventory.json`, the central node registry. All tools depend on this file being valid JSON with correct hostnames and IPs. |
| **IaC** |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 01:34 AM EST.*
