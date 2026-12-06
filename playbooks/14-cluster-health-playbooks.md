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

Collects **temperature sensor data** from every node via SSH. It:

- Connects as user `maynard` with a 3-second connect timeout and 10-second overall timeout.
- Uses `concurrent.futures.ThreadPoolExecutor(max_workers=8)` to fan out checks across all nodes simultaneously.
- Returns formatted output per node (`=== hostname (ip) ===`) or `"no sensor data"` if the SSH command produces nothing.
- Guards against a missing inventory file, returning a clear error message if `inventory.json` doesn't exist.

### `check_docker.py` (Python Tool)

Checks the **Docker service status** and lists running containers on all cluster nodes. It:

- Reads `~/lab-runner/inventory.json` for the node list.
- Imports `SSH_USER` and `SSH_KEY_PATH` from a shared `config` module for authentication.
- Runs `systemctl is-active docker` on each node via SSH with `BatchMode=yes` and a 3-second connect timeout.
- Uses `ThreadPoolExecutor` for concurrent execution across nodes.

### `topology.py` (Telemetry Aggregator)

The **top-level orchestrator** that pulls data from multiple registered tools and merges it into a unified telemetry dictionary:

| Tool Called | Data Extracted |
|-------------|---------------|
| `cluster_health` | Health check results (parsed into sections) |
| `cluster_temps` | Temperature readings (parsed into sections) |
| `cluster_uptime` | Uptime values (split on `:` into host→value map) |

It uses a `REGISTRY` dictionary to look up tool functions by name, calls each one, and parses the raw output into structured maps (`health_map`, `temps_map`, `uptime_map`). This aggregated telemetry feeds downstream dashboards or alerting logic.

---

## 3. How It Is Deployed and Wired Together

### Data Flow

```
inventory.json (node list: ip, hostname, init, docker flag)
        │
        ├──► cluster_health.py ──► failed services + disk usage
        ├──► cluster_temps.py  ──► temperature sensors
        └──► check_docker.py   ──► Docker service + containers
                    │
                    ▼
              topology.py (aggregates all results)
                    │
                    ▼
           Unified telemetry dict → dashboards / alerts
```

### SSH and Authentication

| Aspect | Detail |
|--------|--------|
| **User** | `maynard` (hardcoded in `cluster_temps.py`; configurable via `config.SSH_USER` in `check_docker.py`) |
| **Key path** | `config.SSH_KEY_PATH` (used by `check_docker.py`) |
| **SSH options** | `BatchMode=yes`, `ConnectTimeout=3` |
| **Overall timeout** | 10 seconds per node (`subprocess.run` timeout) |
| **Concurrency** | `ThreadPoolExecutor` with up to 8 workers |

### Ansible vs. Python: When to Use Which

| Scenario | Use |
|----------|-----|
| Quick manual check from a terminal | `ansible-playbook cluster-health.yml` |
| Programmatic / automated telemetry collection | `lab-runner` tools via `topology.py` |
| Need init-system awareness (OpenRC vs. systemd) | `cluster_health.py` |
| Need temperature or Docker-specific data | `cluster_temps.py` / `check_docker.py` |

### Inventory Structure

All Python tools depend on `~/lab-runner/inventory.json`. Each node entry contains at minimum:

| Field | Purpose |
|-------|---------|
| `ip` | SSH target address |
| `hostname` | Display label |
| `init` | Init system (`openrc` or systemd default) |
| `docker` | Boolean flag indicating Docker presence |

The Ansible playbook uses its own inventory (defined in `homelab-iac`), targeting `hosts: all`. The two inventories are independent but should describe the same cluster.

### Deployment Notes

- **No systemd units or cron jobs** are defined for these tools in the provided configuration — they are invoked on demand, either manually or through the `lab-runner` tool registry.
- The Ansible playbook lives in the `homelab-iac` repository and is run with standard `ansible-playbook` commands.
- The Python tools are self-contained modules in `lab-runner/tools/`, registered in a central `REGISTRY` dictionary that `topology.py` consumes. Adding a new health tool requires only dropping a new `.py` file with a `TOOL_NAME`, `TOOL_DESC`, and `run()` function into the tools directory.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 11:55 UTC.*
