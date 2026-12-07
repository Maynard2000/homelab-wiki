# Cluster Operations & Monitoring Scripts

## Overview

The homelab maintains a suite of operational scripts and an Ansible playbook for monitoring cluster health, temperature sensors, and Docker container status across all nodes. These tools live primarily in the `lab-runner/tools/` directory and are orchestrated through a shared node inventory (`~/lab-runner/inventory.json`), enabling fast, parallel diagnostics without manual SSH into each machine.

---

## 1. What Is Installed & Configured

| Component | Location | Purpose |
|-----------|----------|---------|
| `cluster_health.py` | `lab-runner/tools/` | Role-aware health check across all nodes |
| `cluster_temps.py` | `lab-runner/tools/` | Temperature sensor readings from all nodes |
| `check_docker.py` | `lab-runner/tools/` | Docker service status and running containers |
| `cluster-health.yml` | `homelab-iac/playbooks/` | Ansible playbook for uptime, disk, and memory checks |
| `inventory.json` | `~/lab-runner/` | Central node registry (IPs, hostnames, init system, Docker flag) |

All three Python tools share a common architectural pattern: they read `~/lab-runner/inventory.json`, fan out SSH connections in parallel using `concurrent.futures.ThreadPoolExecutor` (max 8 workers), and return formatted text results. Each tool exposes a `run(**kwargs)` entry point, indicating they are designed to be called by a larger orchestration layer (the lab-runner framework) rather than invoked directly from the command line.

---

## 2. What Each Service/Component Does

### `cluster_health.py`

Performs a fast, role-aware health check. For each node in the inventory it:

- **Detects the init system** — if a node uses OpenRC (`init: "openrc"`), it runs `rc-status --crashed`; otherwise it runs `systemctl --failed --no-legend` to find failed systemd units.
- **Checks disk usage** — runs `df -hP` against `/`, `/boot`, `/boot/efi`, and `/boot/firmware`, deduplicates by filesystem using `awk`, filters out `tmpfs`/`devtmpfs` entries, and returns only real filesystems.
- **Handles ephemeral nodes gracefully** — if the node named `sandbox` is unreachable (non-zero return code), it reports `"offline (ephemeral sandbox)"` instead of a hard failure.
- **Returns `"ok"`** for any node where all checks produce empty output, meaning nothing is broken.

SSH connections use `BatchMode=yes` (no interactive prompts), a **2-second** connect timeout, and a **10-second** overall subprocess timeout. The SSH user is `maynard`.

### `cluster_temps.py`

Reads temperature sensors from every node. It constructs a shell command (joined checks), SSHes into each node as `maynard@{ip}` with a **3-second** connect timeout, and returns the sensor output or `"no sensor data"` if nothing is reported. Like `cluster_health.py`, it uses the same `ThreadPoolExecutor(max_workers=8)` pattern and the same `inventory.json` source.

### `check_docker.py`

Checks whether Docker is active on each node and lists running containers. It differs from the other two tools in one key way: it imports `SSH_USER` and `SSH_KEY_PATH` from a separate `config` module rather than hard-coding credentials. This makes it more portable across environments. It runs `systemctl is-active docker` on each node via SSH with `BatchMode=yes` and a **3-second** connect timeout, using `subprocess.check_output` for the status check.

### `cluster-health.yml` (Ansible Playbook)

A complementary Ansible playbook that targets `hosts: all` with `gather_facts: yes`. It runs three tasks sequentially on every node:

| Task | Command | Output |
|------|---------|--------|
| Check system uptime | `uptime` | Displays uptime string |
| Check disk usage | `df -h` | Displays full disk usage table |
| Check memory usage | `free -h` | Displays memory/swap usage |

All tasks use `changed_when: false` to ensure the playbook is idempotent and never reports changes. Results are displayed via `debug` modules.

---

## 3. How It Is Deployed & Wired Together

### Inventory-Driven Architecture

Everything hinges on `~/lab-runner/inventory.json`. This file contains a `"nodes"` array where each entry carries:

| Field | Example | Used By |
|-------|---------|---------|
| `ip` | `192.168.1.x` | All tools (SSH target) |
| `hostname` | `sandbox`, `pi-hole`, etc. | All tools (display label) |
| `init` | `"openrc"` or `"systemd"` | `cluster_health.py` (command selection) |
| `docker` | `true`/`false` | `check_docker.py` (Docker-aware checks) |

The inventory is populated by a `discover_nodes` step (referenced in error messages: *"inventory.json not found. Run discover_nodes first."*), meaning node discovery is a separate, upstream process.

### SSH Connection Details

| Tool | SSH User | Key Path | Connect Timeout | Subprocess Timeout |
|------|----------|----------|-----------------|-------------------|
| `cluster_health.py` | `maynard` (hard-coded) | Default SSH config | 2s | 10s |
| `cluster_temps.py` | `maynard` (hard-coded) | Default SSH config | 3s | 10s |
| `check_docker.py` | From `config.SSH_USER` | From `config.SSH_KEY_PATH` | 3s | Not specified |

All tools use `BatchMode=yes` to prevent interactive password prompts, ensuring fully automated, non-blocking execution.

### Parallel Execution Model

Each Python tool follows the same concurrency pattern:

```
inventory.json → parse nodes → ThreadPoolExecutor(max_workers=8) → SSH fan-out → collect results → join output
```

This means a cluster of N nodes is checked in ⌈N/8⌉ batches, keeping total wall-clock time low even with many nodes.

### Data Flow Summary

```
┌─────────────────┐
│ inventory.json   │  ← discover_nodes populates this
└────────┬────────┘
         │ read by
         ▼
┌─────────────────────────────────────────┐
│  cluster_health.py  cluster_temps.py    │
│  check_docker.py                        │
│  (ThreadPoolExecutor, max 8 workers)    │
└────────┬────────────────────────────────┘
         │ SSH (BatchMode, maynard@{ip})
         ▼
┌─────────────────────────────────────────┐
│  Each cluster node                      │
│  • systemctl / rc-status               │
│  • df -hP                              │
│  • sensors / temp reads                │
│  • systemctl is-active docker          │
└─────────────────────────────────────────┘
```

### Ansible vs. Python Tools

The Ansible playbook (`cluster-health.yml`) and the Python scripts serve overlapping but distinct purposes. The Ansible playbook is a **broader, fact-gathering sweep** (uptime, disk, memory) suitable for periodic audits or CI/CD integration. The Python tools are **lighter-weight, faster, and purpose-specific** — designed for on-demand diagnostics within the lab-runner framework, with role-awareness (init system detection) and ephemeral-node tolerance that the playbook does not implement.

### Recent Changes

The most recent Git activity is a **periodic review** of these scripts, indicating ongoing maintenance rather than new feature development. The tooling is stable and in active use.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 11:48 PM EST.*
