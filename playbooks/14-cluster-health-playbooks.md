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

Reads the same `inventory.json` and SSHes into each node (as user `maynard`) to collect temperature sensor data. It uses a 3-second connect timeout and a 10-second overall subprocess timeout. If no sensor data is returned, it reports `"no sensor data"`. Results are gathered concurrently via a `ThreadPoolExecutor` with up to 8 workers.

### `check_docker.py` (Python Tool)

Checks the status of the Docker service and lists running containers on all cluster nodes. It reads `inventory.json`, then SSHes into each node using the configured `SSH_USER` and `SSH_KEY_PATH` from `config.py`. It runs `systemctl is-active docker` to verify the Docker daemon is running, then enumerates containers. Like the other tools, it uses `ThreadPoolExecutor` for parallel execution.

### `topology.py` (Telemetry Aggregator)

The top-level orchestrator that pulls data from multiple registered tools and merges it into a unified telemetry dictionary. It calls:

- `cluster_health` → parsed into a health map
- `cluster_temps` → parsed into a temperature map
- `cluster_uptime` → parsed line-by-line into a host-to-uptime map

Each tool's raw output is sectioned (delimited by `=== hostname (ip) ===` headers) and parsed into per-host dictionaries, enabling downstream consumers to query any node's health, temps, and uptime in a single call.

---

## 3. How It Is Deployed and Wired Together

### Data Flow

```
inventory.json  ──►  cluster_health.py  ──┐
                 ──►  cluster_temps.py  ──┼──►  topology.py  ──►  unified telemetry dict
                 ──►  check_docker.py   ──┘
```

### Connection Details

| Aspect | Detail |
|--------|--------|
| **SSH user** | `maynard` (hardcoded in `cluster_temps.py`; configurable via `config.SSH_USER` in `check_docker.py`) |
| **SSH key** | `config.SSH_KEY_PATH` (used by `check_docker.py`) |
| **Timeouts** | 3s connect timeout, 10s subprocess timeout |
| **Concurrency** | `ThreadPoolExecutor(max_workers=8)` for temps; `concurrent.futures` for health checks |
| **Inventory source** | `~/lab-runner/inventory.json` — a JSON file with a `"nodes"` array, each entry containing `ip`, `hostname`, `init`, and `docker` fields |

### Ansible vs. Python: When to Use Which

| Scenario | Use |
|----------|-----|
| Quick manual check from the command line | `ansible-playbook cluster-health.yml` |
| Programmatic / automated telemetry collection | `lab-runner` tools via `topology.py` |
| Need init-system awareness (OpenRC vs. systemd) | `cluster_health.py` |
| Need Docker container listing | `check_docker.py` |
| Need temperature sensor data | `cluster_temps.py` |

### Deployment Model

- **No systemd units or daemons** — these are all on-demand tools, not persistent services.
- **No open ports** — all communication is outbound SSH initiated from the control node.
- **No cron or scheduling** — invocation is manual or triggered by the operator through the `lab-runner` interface.
- The Ansible playbook lives in the `homelab-iac` repository and is run ad-hoc; the Python tools live in `lab-runner/tools/` and are registered in a tool registry (`REGISTRY` dict) that `topology.py` queries by name.

### Key Design Decisions

1. **Idempotent by design** — the Ansible playbook uses `changed_when: false` on every task, guaranteeing it never reports a change and never mutates state.
2. **Role-aware checks** — `cluster_health.py` reads the `init` field from inventory to choose the correct service-check command, avoiding false positives on OpenRC-based nodes.
3. **Graceful degradation** — if `inventory.json` is missing, tools return a clear error message rather than crashing. SSH failures are caught and reported per-node without halting the entire sweep.
4. **Deduplication** — disk checks use `awk '!seen[$1]++'` to collapse duplicate filesystem mounts, keeping output concise.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 19:27 UTC.*
