# Cluster Health & Monitoring

## Overview

The homelab maintains cluster health through two complementary layers: an **Ansible playbook** for ad-hoc, on-demand health sweeps across all nodes, and a **Python-based tool suite** inside `lab-runner` that provides programmatic, role-aware health checks with concurrent SSH execution. Together they give the operator a fast, reliable picture of uptime, disk, memory, temperatures, failed services, and Docker container status across every machine in the cluster.

---

## 1. What Is Installed / Configured

| Layer | Artifact | Location |
|-------|----------|----------|
| Ansible | `cluster-health.yml` playbook | `homelab-iac/playbooks/` |
| Python tool | `cluster_health.py` | `lab-runner/tools/` |
| Python tool | `cluster_temps.py` | `lab-runner/tools/` |
| Python tool | `check_docker.py` | `lab-runner/tools/` |
| Topology aggregator | `topology.py` | `lab-runner/` |
| Inventory | `inventory.json` | `~/lab-runner/inventory.json` |

No dedicated systemd service or cron job is referenced in the current codebase for periodic execution—these tools are invoked on demand through the lab-runner tool registry or manually via `ansible-playbook`.

---

## 2. What Each Component Does

### Ansible Playbook — `cluster-health.yml`

A straightforward diagnostic playbook that runs against **all hosts** in the Ansible inventory. It performs three checks and prints results:

| Task | Command | Purpose |
|------|---------|---------|
| System uptime | `uptime` | Confirms nodes are up and shows how long |
| Disk usage | `df -h` | Flags full or nearly-full filesystems |
| Memory usage | `free -h` | Detects memory pressure or swap thrashing |

All tasks are marked `changed_when: false`—this is a read-only diagnostic, never a state-changing operation. The playbook uses `gather_facts: yes`, so Ansible collects OS and network facts before running the checks, which can enrich output if needed.

### `cluster_health.py` — Role-Aware Health Check

This tool reads `inventory.json` and SSHes into each node concurrently using `concurrent.futures.ThreadPoolExecutor`. It is **init-system aware**:

- **OpenRC nodes** (Alpine/Gentoo): runs `rc-status --crashed` to find failed services.
- **systemd nodes**: runs `systemctl --failed --no-legend` for the same purpose.

It also checks disk usage across critical mount points (`/`, `/boot`, `/boot/efi`, `/boot/firmware`), deduplicating by filesystem and filtering out transient filesystems like `tmpfs` and `devtmpfs`. The SSH command uses `BatchMode=yes` and a 3-second connect timeout to avoid hanging on unreachable nodes.

### `cluster_temps.py` — Temperature Sensor Reader

Similar architecture to `cluster_health.py`: it reads `inventory.json`, fans out SSH connections via a thread pool (`max_workers=8`), and runs temperature-sensor commands on each node. Each SSH call uses `BatchMode=yes`, a 3-second connect timeout, and a 10-second subprocess timeout. If no sensor data is returned, it gracefully reports `"no sensor data"` rather than failing.

### `check_docker.py` — Docker Container Status

This tool checks two things on every node that has Docker:

1. **Service status**: runs `systemctl is-active docker` to confirm the Docker daemon is running.
2. **Running containers**: lists active containers on each node.

It reads SSH credentials (`SSH_USER`, `SSH_KEY_PATH`) from a shared `config` module and uses the same `BatchMode=yes` / `ConnectTimeout=3` pattern. It also uses `ThreadPoolExecutor` for concurrent execution across nodes.

### `topology.py` — Telemetry Aggregator

This is the **orchestration layer** that ties the individual tools together. It calls into the lab-runner tool registry (`REGISTRY`) and invokes:

- `cluster_health` → parsed into a health map
- `cluster_temps` → parsed into a temperature map
- `cluster_uptime` → parsed into an uptime map

Each tool's raw output is split into per-host sections using `parse_sections()`, then merged into structured dictionaries keyed by hostname. This gives the operator a single, unified view of cluster state.

---

## 3. How It Is Deployed and Wired Together

### Data Flow

```
inventory.json  ──►  cluster_health.py ──┐
                 ──►  cluster_temps.py ──┼──►  topology.py  ──►  unified cluster view
                 ──►  check_docker.py  ──┘
                                               ▲
Ansible inventory  ──►  cluster-health.yml ────┘ (independent path)
```

### Inventory as the Single Source of Truth

All Python tools read from `~/lab-runner/inventory.json`, which contains a `nodes` array. Each node entry carries:

| Field | Purpose |
|-------|---------|
| `ip` | SSH target address |
| `hostname` | Human-readable node name |
| `init` | Determines which service-check command to use (`openrc` vs. systemd) |
| `docker` | Boolean flag—whether to run Docker checks on this node |

The Ansible playbook uses its own inventory (standard Ansible hosts/groups), making it independent of the Python tooling.

### SSH Connection Pattern

Every Python tool follows the same hardened SSH pattern:

```
ssh -o BatchMode=yes -o ConnectTimeout=3 <user>@<ip> '<commands>'
```

- **`BatchMode=yes`** prevents interactive password prompts from blocking automation.
- **`ConnectTimeout=3`** ensures unreachable nodes don't stall the entire sweep.
- **`check_docker.py`** additionally passes an explicit `-i {SSH_KEY_PATH}` for key-based auth.

### Concurrency Model

All Python tools use `concurrent.futures.ThreadPoolExecutor` to check nodes in parallel rather than sequentially. `cluster_temps.py` explicitly sets `max_workers=8`; the others use defaults. This keeps sweep times bounded even as the cluster grows.

### Tool Registry Integration

The lab-runner maintains a `REGISTRY` dictionary that maps tool names to their `run()` functions. Each tool module exports `TOOL_NAME`, `TOOL_DESC`, and a `run(**kwargs)` entry point. `topology.py` calls these registry entries by name, making it straightforward to add new health-check tools without modifying the aggregator.

### Deployment Summary

| Aspect | Detail |
|--------|--------|
| **Trigger** | Manual invocation via lab-runner CLI or `ansible-playbook` |
| **Scheduling** | None—no cron or systemd timer in current codebase |
| **Auth** | SSH key-based (`BatchMode=yes`), credentials from `config.py` or defaults |
| **State** | Stateless—no databases or persistent caches; results are printed/returned as strings |
| **Failure handling** | Timeouts and missing data are caught gracefully; tools return partial results rather than crashing |

This design keeps the monitoring layer lightweight and dependency-free: no Prometheus, no Grafana, no alerting daemon—just fast, parallel SSH probes that answer the question *"is everything okay right now?"* in seconds.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 21:17 UTC.*
