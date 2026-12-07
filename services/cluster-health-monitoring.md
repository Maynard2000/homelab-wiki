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

It also checks disk usage across critical mount points (`/`, `/boot`, `/boot/efi`, `/boot/firmware`), deduplicating by filesystem and filtering out transient filesystems like `tmpfs` and `devtmpfs` via an `awk`/`grep` pipeline. The node's `docker` flag in inventory is read so downstream logic can conditionally include container checks.

### `cluster_temps.py` — Temperature Sensor Reader

Connects to each node via SSH (`maynard@{ip}`, `BatchMode=yes`, 3-second connect timeout, 10-second overall timeout) and runs hardware sensor checks. Results are collected concurrently with a thread pool of up to 8 workers. If no sensor data is available, it gracefully reports `"no sensor data"`. Output is formatted per-host with a header line like `=== hostname (ip) ===`.

### `check_docker.py` — Docker Service & Container Status

Reads `inventory.json`, then SSHes into each node using the configured `SSH_USER` and `SSH_KEY_PATH` from `lab-runner/config.py`. It runs `systemctl is-active docker` to verify the Docker daemon is running, then lists running containers. Like the other tools, it uses `ThreadPoolExecutor` for concurrent execution across nodes.

### `topology.py` — Telemetry Aggregator

This is the **orchestration layer**. It pulls raw output from three registered tools—`cluster_health`, `cluster_temps`, and `cluster_uptime`—then parses and merges them into a unified telemetry dictionary. It uses `parse_sections()` to split multi-host output into per-node maps, and a simple colon-delimited parser for uptime data. This aggregated view feeds any dashboard or downstream consumer.

---

## 3. How It Is Deployed and Wired Together

### Data Flow

```
inventory.json
      │
      ├──► Ansible (cluster-health.yml) ──► SSH to all hosts ──► uptime / df / free
      │
      └──► lab-runner tool registry
               │
               ├──► cluster_health.py  ──► concurrent SSH ──► failed services + disk
               ├──► cluster_temps.py   ──► concurrent SSH ──► temperature sensors
               ├──► check_docker.py    ──► concurrent SSH ──► docker status + containers
               │
               └──► topology.py ──► calls all three ──► merged telemetry dict
```

### SSH and Authentication

All Python tools use **key-based SSH** with `BatchMode=yes` (no interactive prompts) and short connect timeouts (3 seconds) to avoid hanging on unreachable nodes. `check_docker.py` explicitly references `SSH_KEY_PATH` and `SSH_USER` from the lab-runner config module. `cluster_temps.py` hardcodes the `maynard` user. The Ansible playbook relies on Ansible's own SSH/privilege configuration.

### Concurrency Model

Every Python tool uses `concurrent.futures.ThreadPoolExecutor` to fan out SSH checks in parallel. `cluster_temps.py` caps at 8 workers; the others use the default pool sizing. This keeps a full-cluster sweep fast even with many nodes.

### Tool Registry Integration

The `lab-runner` tool registry maps tool names (e.g., `"cluster_health"`, `"cluster_temps"`) to their `run()` functions. `topology.py` looks up tools by name in `REGISTRY` and calls them, meaning any tool can be added or replaced without modifying the aggregator.

### Invocation

- **Ansible**: `ansible-playbook homelab-iac/playbooks/cluster-health.yml`
- **Python tools**: invoked through the lab-runner interface or directly via their `run()` entry points.
- **No scheduled automation**: there is no cron job or systemd timer in the current codebase—these are on-demand diagnostics.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 07:22 AM EST.*
