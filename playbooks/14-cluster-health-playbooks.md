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
| `topology.py` | `lab-runner/` | Telemetry aggregator |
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

All tasks are marked `changed_when: false` — they are purely informational and never alter system state. Results are displayed via `debug` messages. The playbook uses `gather_facts: yes`, so Ansible collects OS and hardware facts before running the tasks.

### `cluster_health.py` (Python Tool)

A **role-aware** health checker that reads `~/lab-runner/inventory.json` to discover all nodes. For each node it:

1. **Detects the init system** — if a node uses OpenRC (`init: openrc`), it runs `rc-status --crashed`; otherwise it runs `systemctl --failed --no-legend` to find failed systemd units.
2. **Checks disk usage** on critical partitions (`/`, `/boot`, `/boot/efi`, `/boot/firmware`), deduplicating by filesystem and filtering out `tmpfs`/`devtmpfs` noise.

It uses `concurrent.futures` to check nodes in parallel. The tool is registered in the `lab-runner` tool registry under the name `cluster_health` and invoked programmatically.

### `cluster_temps.py` (Python Tool)

Reads `inventory.json` and SSHes into each node (as user `maynard`, with a 3-second connect timeout and 10-second overall timeout) to collect temperature sensor data. If no sensor data is returned, it reports `"no sensor data"`. Like `cluster_health.py`, it uses a `ThreadPoolExecutor` (max 8 workers) to query all nodes concurrently. It is registered as `cluster_temps` in the tool registry.

### `check_docker.py` (Python Tool)

Checks the status of the Docker service and lists running containers on all cluster nodes. It reads `inventory.json`, then for each node SSHes in (using `SSH_USER` and `SSH_KEY_PATH` from the `config` module) and runs `systemctl is-active docker` to verify the daemon is running. It is registered as `check_docker` in the tool registry.

### `topology.py` (Telemetry Aggregator)

The top-level orchestrator. It calls three registered tools in sequence — `cluster_health`, `cluster_temps`, and `cluster_uptime` — then parses their raw text output into structured maps (`health_map`, `temps_map`, `uptime_map`). The uptime parser splits on `:` to extract host-to-value pairs. This aggregated telemetry feeds the topology view and any downstream dashboards or alerts.

---

## 3. How It Is Deployed and Wired Together

### Data Flow

```
inventory.json
      │
      ▼
┌─────────────────────────────────────────────┐
│  lab-runner tool registry                   │
│                                             │
│  cluster_health ──► SSH ──► each node       │
│  cluster_temps  ──► SSH ──► each node       │
│  check_docker   ──► SSH ──► each node       │
│  cluster_uptime ──► SSH ──► each node       │
└─────────────────────────────────────────────┘
      │
      ▼
  topology.py  (parse_sections → structured maps)
      │
      ▼
  Topology / Dashboard output
```

### Connectivity Details

| Aspect | Detail |
|--------|--------|
| **Transport** | SSH (`BatchMode=yes`, `ConnectTimeout=3`) |
| **User** | `maynard` (hardcoded in `cluster_temps.py`; configurable via `SSH_USER` in `check_docker.py`) |
| **Key auth** | `SSH_KEY_PATH` from `lab-runner/config.py` |
| **Concurrency** | `ThreadPoolExecutor` — 8 workers for temps, default pool for health |
| **Timeout** | 10 seconds per node (`cluster_temps.py`) |

### `inventory.json` Schema

Each node entry in the `"nodes"` array carries:

| Field | Purpose |
|-------|---------|
| `ip` | Node IP address for SSH |
| `hostname` | Human-readable node name |
| `init` | Init system (`openrc` or systemd) — drives failed-service check logic |
| `docker` | Boolean flag indicating whether Docker is present on the node |

### Deployment Model

- **No systemd units or daemons** — these are on-demand tools, not persistent services. They are invoked manually or by the `lab-runner` orchestrator.
- **Ansible playbook** is run ad-hoc via `ansible-playbook cluster-health.yml` against the Ansible inventory (separate from `inventory.json`).
- **Python tools** are invoked through the `lab-runner` registry (`REGISTRY["tool_name"]["fn"]()`), making them callable from any script or REPL within the lab-runner environment.
- **`topology.py`** ties everything together by calling multiple tools and merging results into a unified telemetry snapshot.

### Key Design Decisions

1. **Idempotent by design** — all checks are read-only; nothing modifies node state.
2. **Init-system awareness** — the health tool adapts its failed-service command based on whether a node runs OpenRC or systemd, avoiding false negatives on Alpine/Gentoo-based nodes.
3. **Graceful degradation** — if `inventory.json` is missing, tools return a clear error message rather than crashing. SSH timeouts prevent a single unreachable node from blocking the entire sweep.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 05:22 AM EST.*
