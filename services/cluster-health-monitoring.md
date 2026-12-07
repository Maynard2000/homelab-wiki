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

It also checks disk usage across critical mount points (`/`, `/boot`, `/boot/efi`, `/boot/firmware`), deduplicating by filesystem and filtering out transient filesystems like `tmpfs` and `devtmpfs`. The SSH connection uses `BatchMode=yes` and a `ConnectTimeout=3` to avoid hanging on unreachable nodes.

### `cluster_temps.py` — Temperature Sensor Reader

Uses the same concurrent SSH pattern to query hardware temperature sensors on each node. It joins multiple sensor-reading commands into a single SSH invocation, captures stdout/stderr, and falls back to `"no sensor data"` if nothing is returned. Runs with a 10-second timeout per node and a thread pool of up to 8 workers.

### `check_docker.py` — Docker Service & Container Status

Reads `inventory.json` and SSHes into each node to:

1. Check whether the Docker service is active (`systemctl is-active docker`).
2. List running containers.

It uses the `SSH_USER` and `SSH_KEY_PATH` from the lab-runner `config` module, ensuring consistent authentication across all tools.

### `topology.py` — Telemetry Aggregator

The top-level orchestrator. It calls into the tool registry (`REGISTRY`) to invoke `cluster_health`, `cluster_temps`, and `cluster_uptime`, then parses their structured output into per-host maps. This is how the lab-runner presents a unified cluster view—health, temps, and uptime merged into a single telemetry dictionary.

---

## 3. How It Is Deployed and Wired Together

### Data Flow

```
┌─────────────────────────────────────────────────────────┐
│                    lab-runner                           │
│                                                         │
│  inventory.json ──► cluster_health.py ──┐               │
│                   ──► cluster_temps.py ─┼──► topology.py│
│                   ──► check_docker.py  ─┘   (aggregator)│
│                                                         │
│  Tool Registry (REGISTRY dict)                          │
│    "cluster_health" → fn                               │
│    "cluster_temps"  → fn                               │
│    "cluster_uptime" → fn                               │
└─────────────────────────────────────────────────────────┘
         │ SSH (BatchMode, key auth)
         ▼
┌────────────────────────────────────────┐
│  Cluster Nodes (from inventory.json)  │
│  Each node: ip, hostname, init,       │
│  docker flag                          │
└────────────────────────────────────────┘
```

### SSH Connection Details

| Parameter | Value | Source |
|-----------|-------|--------|
| User | `maynard` (or `SSH_USER` from config) | Hardcoded in `cluster_temps.py`; config-driven in `check_docker.py` |
| Auth | SSH key (`SSH_KEY_PATH`) | `config.py` in lab-runner |
| Batch mode | `BatchMode=yes` | Prevents interactive prompts |
| Connect timeout | 3 seconds | Avoids blocking on dead nodes |
| Command timeout | 10 seconds | `cluster_temps.py` subprocess timeout |
| Concurrency | `ThreadPoolExecutor(max_workers=8)` | Parallel checks across nodes |

### Inventory Structure

All Python tools depend on `~/lab-runner/inventory.json` with this schema:

```json
{
  "nodes": [
    {
      "ip": "192.168.x.x",
      "hostname": "node-name",
      "init": "systemd" | "openrc",
      "docker": true | false
    }
  ]
}
```

The `init` field determines which service-check command is used. The `docker` field gates whether Docker checks are relevant for a given node.

### Ansible vs. Python Tooling

| Aspect | Ansible Playbook | Python Tools |
|--------|-----------------|--------------|
| Invocation | `ansible-playbook cluster-health.yml` | Via lab-runner tool registry or direct call |
| Concurrency | Ansible forks (default) | `ThreadPoolExecutor` (8 workers) |
| Init-system awareness | No | Yes (OpenRC vs. systemd) |
| Docker checks | No | Yes (`check_docker.py`) |
| Temperature checks | No | Yes (`cluster_temps.py`) |
| Output format | Debug messages per host | Structured sections parsed by `topology.py` |
| Use case | Quick manual sweep | Programmatic, integrated monitoring |

### Deployment Notes

- **No systemd timers or cron jobs** are configured for automated periodic runs. All tools are invoked on demand.
- The Ansible playbook lives in the `homelab-iac` repository and uses the standard Ansible inventory (hosts defined in Ansible's own inventory format, separate from `inventory.json`).
- The Python tools are self-contained within `lab-runner/tools/` and registered in the tool registry at startup, making them callable by name through the lab-runner interface.
- `topology.py` acts as the integration layer—it does not run on remote nodes itself but orchestrates the other tools and merges their output into a unified cluster health view.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 10:38 PM EST.*
