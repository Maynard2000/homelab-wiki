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

It also checks disk usage across critical mount points (`/`, `/boot`, `/boot/efi`, `/boot/firmware`), deduplicating by filesystem and filtering out transient filesystems like `tmpfs` and `devtmpfs` via an `awk`/`grep` pipeline. The tool is registered in the lab-runner tool registry under the name `cluster_health`.

### `cluster_temps.py` — Temperature Monitoring

Connects to each node via SSH (user `maynard`, batch mode, 3-second connect timeout) and reads hardware temperature sensors. Results are collected concurrently with a thread pool of up to 8 workers. If a node returns no sensor data, the output gracefully falls back to `"no sensor data"`. Each node's result is formatted with a header line showing hostname and IP.

### `check_docker.py` — Docker Container Status

Checks the status of the Docker service (`systemctl is-active docker`) and lists running containers on all cluster nodes. It reads `inventory.json` for node addresses and uses SSH credentials from a shared `config` module (`SSH_USER`, `SSH_KEY_PATH`). Like the other tools, it uses `ThreadPoolExecutor` for concurrent execution.

### `topology.py` — Telemetry Aggregator

This is the glue layer. The `collect_telemetry()` function pulls raw output from three registered tools—`cluster_health`, `cluster_temps`, and `cluster_uptime`—and parses their sectioned output into structured maps. Health and temperature results are parsed via a `parse_sections()` helper; uptime results are split on `:` to build a host-to-value dictionary. This aggregated telemetry feeds the lab-runner's topology view.

---

## 3. How It Is Deployed and Wired Together

### Inventory: The Single Source of Truth

All Python tools depend on `~/lab-runner/inventory.json`. This file contains a `nodes` array where each entry carries:

| Field | Example | Used By |
|-------|---------|---------|
| `ip` | `192.168.1.50` | All SSH-based tools |
| `hostname` | `node-alpha` | Output labels |
| `init` | `openrc` or `systemd` | `cluster_health.py` (service check selection) |
| `docker` | `true`/`false` | `check_docker.py` (node filtering) |

The Ansible playbook uses its own inventory (defined in `homelab-iac`), so the two systems maintain separate but overlapping node lists.

### Execution Flow

```
Operator invokes tool
        │
        ▼
  lab-runner tool registry
        │
        ├── cluster_health.py ──► reads inventory.json
        │       │                    │
        │       │   ThreadPoolExecutor (concurrent SSH)
        │       │                    │
        │       ▼                    ▼
        │   Each node: init-aware service check + disk check
        │
        ├── cluster_temps.py ───► reads inventory.json
        │       │                    │
        │       │   ThreadPoolExecutor(max_workers=8)
        │       ▼                    ▼
        │   Each node: SSH → read sensors
        │
        ├── check_docker.py ────► reads inventory.json
        │       │                    │
        │       │   ThreadPoolExecutor
        │       ▼                    ▼
        │   Each node: systemctl is-active docker + container list
        │
        └── topology.py ────────► calls all three tools
                │
                ▼
            parse_sections() → structured maps → topology view
```

### SSH Details

All Python tools use **batch-mode SSH** (`-o BatchMode=yes`) to avoid interactive password prompts, with a **3-second connect timeout** to prevent hung nodes from blocking the sweep. `check_docker.py` additionally specifies an explicit key path via `SSH_KEY_PATH` from the shared config module. The Ansible playbook relies on Ansible's own SSH configuration (typically defined in `ansible.cfg` or host variables).

### Deployment Model

There is **no systemd timer, cron job, or daemon** configured for periodic health sweeps in the current codebase. Both the Ansible playbook and the Python tools are **on-demand**:

- **Ansible**: invoked manually with `ansible-playbook playbooks/cluster-health.yml`.
- **Python tools**: invoked through the lab-runner tool registry (e.g., via a chat interface or CLI), which calls the registered `run()` function for each tool.

This keeps the monitoring layer lightweight—no background processes to maintain—but means health checks are reactive rather than proactive. The operator triggers a sweep when they want a snapshot, or `topology.py` pulls a combined view when the topology is queried.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 17:15 UTC.*
