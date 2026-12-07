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

It also checks disk usage across critical mount points (`/`, `/boot`, `/boot/efi`, `/boot/firmware`), deduplicating by filesystem and filtering out transient filesystems like `tmpfs` and `devtmpfs`. The node's `init` and `docker` fields from inventory determine which checks run.

### `cluster_temps.py` — Temperature Sensor Reader

Connects to each node via SSH (`maynard@{ip}`) with a 3-second connect timeout and 10-second overall timeout. It runs hardware sensor checks, returning `"no sensor data"` if nothing is reported. Like `cluster_health.py`, it uses `ThreadPoolExecutor(max_workers=8)` for concurrent execution across all nodes.

### `check_docker.py` — Docker Service & Container Status

Imports `SSH_USER` and `SSH_KEY_PATH` from a shared `config` module. For each node in `inventory.json`, it SSHes in and runs `systemctl is-active docker` to verify the Docker daemon is running, then lists running containers. This gives a quick snapshot of which workloads are live across the cluster.

### `topology.py` — Telemetry Aggregator

The topology module pulls output from three registered tools—`cluster_health`, `cluster_temps`, and `cluster_uptime`—and parses their structured output into maps keyed by hostname. It uses a `parse_sections` helper to split multi-node output into per-host dictionaries, then merges them into a unified telemetry view. This is the data source for any dashboard or status display.

---

## 3. How It Is Deployed and Wired Together

### SSH Connectivity

All Python tools share the same connection pattern:

| Parameter | Value |
|-----------|-------|
| SSH user | `maynard` (hardcoded in `cluster_temps.py`; imported from `config` in `check_docker.py`) |
| Key path | `SSH_KEY_PATH` from `config` module |
| Batch mode | `BatchMode=yes` (no interactive prompts) |
| Connect timeout | 3 seconds |
| Execution timeout | 10 seconds (per-node) |
| Concurrency | `ThreadPoolExecutor` with up to 8 workers |

### Inventory as Single Source of Truth

All tools read from `~/lab-runner/inventory.json`, which contains a `"nodes"` array. Each node entry provides:

- `ip` — address for SSH
- `hostname` — display name
- `init` — init system (`"openrc"` or systemd)
- `docker` — boolean flag indicating Docker presence

The Ansible playbook uses its own inventory (standard Ansible hosts/groups), but the Python tools are self-contained and rely solely on `inventory.json`.

### Tool Registry Integration

Each Python tool exposes a `TOOL_NAME`, `TOOL_DESC`, and a `run(**kwargs)` function. These are registered in a central `REGISTRY` dictionary inside `lab-runner`. The topology aggregator calls them by name:

```
REGISTRY["cluster_health"]["fn"]()
REGISTRY["cluster_temps"]["fn"]()
REGISTRY["cluster_uptime"]["fn"]()
```

This registry pattern means tools are discoverable and callable without hardcoding imports—`lab-runner` can expose them as commands or API endpoints.

### Data Flow Summary

```
inventory.json
      │
      ▼
┌─────────────────────────────────────┐
│  ThreadPoolExecutor (max 8 workers) │
│                                     │
│  SSH → node 1 → checks → output    │
│  SSH → node 2 → checks → output    │
│  SSH → node N → checks → output    │
└─────────────────────────────────────┘
      │
      ▼
  Raw text output (sectioned by host)
      │
      ▼
  topology.py → parse_sections() → per-host maps
      │
      ▼
  Unified telemetry dict (health + temps + uptime)
```

### Execution Model

| Method | Trigger | Scope |
|--------|---------|-------|
| `ansible-playbook cluster-health.yml` | Manual operator invocation | All Ansible-managed hosts |
| `lab-runner` tool call | On-demand via registry | All nodes in `inventory.json` |
| `topology.py` | Called by dashboard or status tool | Aggregates all three health tools |

There is no scheduled/periodic execution configured in the current codebase. All monitoring is pull-based and operator-initiated.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 02:27 PM EST.*
