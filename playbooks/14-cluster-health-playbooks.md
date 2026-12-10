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

All tasks are marked `changed_when: false` — they are purely informational and never alter system state. Results are displayed via `debug` messages after each command registers its output.

### `cluster_health.py`

Runs a fast, read-only health check across all discovered cluster nodes listed in `inventory.json`. It connects to each node via SSH and gathers key metrics concurrently.

### `cluster_temps.py`

Reports CPU and GPU temperatures in Celsius across all discovered cluster nodes in `inventory.json`. Useful for spotting thermal throttling or failing fans.

### `check_docker.py`

Checks the status of the Docker service and lists running containers on all cluster nodes. For example, it reports that `pihole` runs a `caddy:2-alpine` container, while `orin-nano` runs `otterwiki` and `qdrant`.

### `cluster_uptime.py`

Reports uptime and 1-minute load average across all nodes in `inventory.json`.

### `audit_node.py`

Runs a safe, read-only baseline and disk audit on a target node from `inventory.json`.

### `discover_nodes.py`

Scans the local LAN to discover SSH-accessible cluster nodes, detects their OS, init system, hardware, RAM, GPU, and Docker status, then updates `inventory.json` and `inventory.md`.

---

## 3. How It Is Deployed and Wired Together

### Inventory Flow

```
discover_nodes.py  ──writes──▶  inventory.json  ──read by──▶  all Python tools
homelab-iac/inventory.ini  ──used by──▶  cluster-health.yml (Ansible)
```

The Ansible playbook uses `homelab-iac/inventory.ini` as its host source. The Python tools all read from `~/lab-runner/inventory.json`, which is populated and maintained by `discover_nodes.py`.

### Recent Changes (from Git history)

- **`reset_sandbox` tool added** — a verified tool for immutable overlayroot resets, now gated behind the mutating-tools confirmation gate. It passes `homelab-iac/inventory.ini` and verifies boot timestamp changes after reset.
- **`create_tool` hardened** — fence/think stripping and syntax retry logic improved for reliability.
- **Node rename** — `pi4-worker-01` renamed to `worker-01` in telemetry metadata, triage, and inventory.
- **Background hang-watchdog** — a 180-second watchdog wired into task heartbeats and the ticket engine to detect and flag hung operations.

### Execution Model

- **Ansible**: invoked manually via `ansible-playbook cluster-health.yml`. Runs over SSH using credentials configured in `inventory.ini`.
- **Python tools**: invoked via the `lab-runner` task engine. Each tool SSHes into nodes listed in `inventory.json`, runs commands concurrently, and returns structured results. The hang-watchdog (180s timeout) ensures no single node blocks the entire sweep.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 03:05 AM EST.*
