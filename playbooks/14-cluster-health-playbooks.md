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

A straightforward diagnostic playbook that runs against **all hosts** in the Ansible inventory. It performs three checks and prints the results:

| Task | Command | Purpose |
|------|---------|---------|
| Check system uptime | `uptime` | How long each node has been running |
| Check disk usage | `df -h` | Filesystem capacity and free space |
| Check memory usage | `free -h` | RAM and swap consumption |

All tasks are marked `changed_when: false` — they are purely informational and never alter system state. Results are displayed via `debug` messages. The playbook uses `gather_facts: yes`, so Ansible collects OS and hardware facts before running the tasks.

### `cluster_health.py` (Python Tool)

Runs a fast, read-only health check across all discovered cluster nodes listed in `inventory.json`. It connects to each node over SSH and collects key system metrics concurrently, giving the operator a consolidated health snapshot without manual per-node logins.

### `cluster_temps.py` (Python Tool)

Reports **CPU and GPU temperatures in Celsius** across all discovered cluster nodes in `inventory.json`. Useful for spotting thermal anomalies or fan failures before they cause throttling or hardware damage.

### `check_docker.py` (Python Tool)

Checks the status of the **Docker service** and lists **running containers** on all cluster nodes. This gives a quick overview of containerized workloads and whether the Docker daemon is healthy on each machine.

### `cluster_uptime.py` (Python Tool)

Reports **uptime and 1-minute load average** across all nodes in `inventory.json`. This is a lightweight way to verify that all nodes are reachable and to gauge current CPU pressure.

### `audit_node.py` (Python Tool)

Runs a safe, read-only **baseline and disk audit** on a target node from `inventory.json`. Useful for verifying filesystem integrity and disk layout on individual machines.

### `discover_nodes.py` (Python Tool)

Scans the local LAN to discover SSH-accessible cluster nodes. It detects each node's **OS, init system, hardware, RAM, GPU, and Docker status**, then updates both `inventory.json` and `inventory.md` with the results. This is the tool that keeps the node inventory current.

### `inventory.json` (Node Inventory)

The central JSON file that tracks all discovered cluster nodes. Every Python health tool reads from this file to determine which nodes to connect to. It is updated by `discover_nodes.py` and serves as the single source of truth for cluster membership.

---

## 3. How It Is Deployed and Wired Together

### Ansible Layer

- **Playbook location:** `homelab-iac/playbooks/cluster-health.yml`
- **Target:** `hosts: all` — runs against every host in the Ansible inventory
- **Execution:** Invoked manually via `ansible-playbook cluster-health.yml` when the operator wants a quick cluster-wide diagnostic
- **Facts gathering:** Enabled (`gather_facts: yes`), so Ansible collects OS and hardware details before running tasks
- **Safety:** All tasks use `changed_when: false` — the playbook is strictly read-only

### Python Tool Suite (`lab-runner`)

- **Location:** `~/lab-runner/tools/`
- **Inventory source:** All tools read node addresses from `~/lab-runner/inventory.json`
- **Connection method:** SSH-based — each tool connects to nodes over the network
- **Concurrency:** Tools are designed to query multiple nodes, providing aggregated results
- **Discovery workflow:**
  1. Run `discover_nodes.py` to scan the LAN and populate `inventory.json`
  2. Run any health tool (`cluster_health`, `cluster_temps`, `check_docker`, `cluster_uptime`, `audit_node`) to query all nodes in the inventory

### Data Flow Summary

```
LAN Scan → discover_nodes.py → inventory.json
                                    ↓
                    ┌───────────────┼───────────────┐
                    ↓               ↓               ↓
             cluster_health   cluster_temps   check_docker
             cluster_uptime   audit_node
                    ↓               ↓               ↓
              Consolidated health report to operator
```

The Ansible playbook operates independently of the Python suite and uses the Ansible inventory (not `inventory.json`) for its target list. Both approaches complement each other: Ansible for infrastructure-as-code workflows, Python tools for rapid ad-hoc telemetry.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 02:32 AM EST.*
