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

All tasks are marked `changed_when: false` — they are purely informational and never alter system state. Each command's output is captured via `register` and displayed with a `debug` task for clean, readable console output.

### `cluster_health.py`

Runs a fast, read-only health check across all discovered cluster nodes listed in `inventory.json`. It connects to each node over SSH and gathers key metrics concurrently, giving the operator a consolidated health snapshot.

### `cluster_temps.py`

Reports CPU and GPU temperatures in Celsius across all discovered cluster nodes in `inventory.json`. Useful for spotting thermal issues before they cause throttling or hardware damage.

### `check_docker.py`

Checks the status of the Docker service and lists running containers on all cluster nodes. Recent output from a live run shows:

- **pihole** — Docker active, running `caddy:2-alpine`
- **orin-nano** — Docker active, running `otterwiki:2` and `qdrant/qdrant:latest`
- **sandbox** — Docker active, no running containers
- **ai-master** — Docker active, no running containers
- **agx-orin** — Docker active, no running containers

### `cluster_uptime.py`

Reports uptime and 1-minute load average across all nodes in `inventory.json`. This is the quickest way to spot a node that recently rebooted or is under heavy load.

### `audit_node.py`

Runs a safe, read-only baseline and disk audit on a target node from `inventory.json`. Use this when you need a deeper look at a single node's filesystem and configuration state.

### `discover_nodes.py`

Scans the local LAN to discover SSH-accessible cluster nodes. It detects each node's OS, init system, hardware, RAM, GPU, and Docker status, then updates both `inventory.json` and `inventory.md` automatically. This is the tool that keeps the node inventory current as hardware changes.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbook Execution

The `cluster-health.yml` playbook lives in `homelab-iac/playbooks/` and targets `hosts: all`, meaning it runs against every host defined in `homelab-iac/inventory.ini`. It uses `gather_facts: yes` to collect basic system information before running its three diagnostic commands. Execution is manual — triggered by the operator via:

```bash
ansible-playbook -i inventory.ini playbooks/cluster-health.yml
```

No systemd timer or cron job drives this playbook; it is strictly on-demand.

### Python Tool Suite (`lab-runner`)

The Python tools in `lab-runner/tools/` share a common pattern:

- **Inventory source**: All tools read from `~/lab-runner/inventory.json` (maintained by `discover_nodes.py`).
- **Connection method**: SSH into each node using credentials and hostnames from the inventory.
- **Concurrency**: Tools like `cluster_health.py` connect to multiple nodes in parallel for speed.
- **Read-only guarantee**: All tools are designed to be non-mutating — they gather data but never change node state.

### Recent Infrastructure Changes

Per recent commits, several important updates affect the monitoring stack:

- **`reset_sandbox` tool added** — A verified tool for immutable overlayroot resets, now gated behind the mutating-tools confirmation gate. It passes `homelab-iac/inventory.ini` and verifies boot timestamp changes after reset.
- **Node rename** — `pi4-worker-01` has been renamed to `worker-01` across telemetry metadata, triage, and inventory files.
- **Hang-watchdog wired in** — A 180-second background hang-watchdog is now integrated into task heartbeats and the ticket engine, improving detection of unresponsive nodes.
- **`create_tool` hardening** — Fence/think stripping and syntax retry logic have been hardened for tool creation workflows.

### Data Flow Summary

```
LAN Scan → discover_nodes.py → inventory.json
                                    ↓
                    ┌───────────────┼───────────────┐
                    ↓               ↓               ↓
             cluster_health   cluster_temps    check_docker
             cluster_uptime   audit_node
                    ↓               ↓               ↓
              Console Output / Operator Review

homelab-iac/inventory.ini → cluster-health.yml → Console Output
```

The Ansible playbook and the Python tools operate independently — Ansible uses its own `inventory.ini`, while the Python suite uses `inventory.json`. Both ultimately serve the same purpose: giving the operator a clear, fast picture of cluster health without modifying any node.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 08:31 PM EST.*
