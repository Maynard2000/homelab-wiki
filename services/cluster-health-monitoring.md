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

Follows the same concurrent SSH pattern as `cluster_health.py`. It connects to each node (as user `maynard`) and collects hardware temperature sensor data. If no sensor data is available, it gracefully reports `"no sensor data"` rather than failing. Results are formatted per-host with hostname and IP headers.

### `check_docker.py` — Docker Container Status

Reads `inventory.json` and SSHes into each node to:

1. Check whether the Docker service is active (`systemctl is-active docker`).
2. List running containers on nodes that have Docker installed.

It uses the `SSH_USER` and `SSH_KEY_PATH` from the lab-runner `config` module, ensuring consistent authentication across all tools.

### `topology.py` — Telemetry Aggregator

This is the **integration layer**. It pulls output from three registered tools—`cluster_health`, `cluster_temps`, and `cluster_uptime`—and parses their structured output into maps keyed by hostname. This aggregated telemetry feeds the lab-runner's topology awareness, giving a unified view of cluster state without the operator needing to run each tool individually.

---

## 3. How It Is Deployed and Wired Together

### Data Flow

```
inventory.json (~/lab-runner/)
        │
        ├──► cluster_health.py ──► SSH to each node ──► failed services + disk
        ├──► cluster_temps.py  ──► SSH to each node ──► temperature sensors
        ├──► check_docker.py   ──► SSH to each node ──► Docker status
        │
        └──► topology.py ──► calls registered tools ──► parsed telemetry maps
```

### Inventory as Single Source of Truth

All Python tools read from `~/lab-runner/inventory.json`, which contains a `nodes` array. Each node entry carries:

| Field | Purpose |
|-------|---------|
| `ip` | SSH target address |
| `hostname` | Human-readable label |
| `init` | Determines which service-check command to use (`openrc` vs systemd) |
| `docker` | Boolean flag indicating whether to run Docker checks |

### SSH Connection Pattern

Every Python tool uses the same hardened SSH invocation:

```
ssh -o BatchMode=yes -o ConnectTimeout=3 <user>@<ip> '<commands>'
```

- **`BatchMode=yes`** — prevents interactive password prompts; relies on key-based auth.
- **`ConnectTimeout=3`** — fails fast on unreachable nodes (3-second ceiling).
- **`ThreadPoolExecutor(max_workers=8)`** — runs up to 8 nodes concurrently, keeping total sweep time low even with many machines.

### Ansible vs. Python Tools — When to Use Which

| Scenario | Tool |
|----------|------|
| Quick manual check from terminal | `ansible-playbook cluster-health.yml` |
| Programmatic / automated health sweep | `cluster_health.py` via lab-runner registry |
| Temperature monitoring | `cluster_temps.py` |
| Docker-specific audit | `check_docker.py` |
| Unified cluster telemetry | `topology.py` (calls all tools internally) |

### No Persistent Daemon

Neither layer runs as a systemd service or cron job. These are **on-demand tools** invoked by the operator or by `topology.py` when it needs fresh telemetry. This keeps the cluster footprint minimal—no background processes consuming resources just for monitoring.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 19:20 UTC.*
