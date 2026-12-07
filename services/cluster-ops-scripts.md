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

Reads temperature sensor data from every node. It follows the same parallel fan-out pattern as `cluster_health.py`:

- Connects via SSH with `BatchMode=yes` and a **3-second** connect timeout (slightly more lenient than the health check).
- Joins all sensor-reading commands into a single SSH command string and executes it with a **10-second** subprocess timeout.
- If a node returns no output, it reports `"no sensor data"` rather than failing.
- Output is formatted per-node as `=== hostname (ip) ===` followed by the raw sensor readings.

The `run()` entry point checks for `inventory.json` existence first; if missing, it returns a helpful message directing the operator to run `discover_nodes` first.

### `check_docker.py`

Verifies Docker daemon health across the cluster:

- Imports `SSH_USER` and `SSH_KEY_PATH` from a shared `config` module (unlike the other two tools which hardcode `maynard`), making it more configurable.
- Uses an explicit SSH key path (`-i {SSH_KEY_PATH}`) rather than relying on the default SSH agent.
- Runs `systemctl is-active docker` on each node to confirm the Docker daemon is running.
- Uses `subprocess.check_output` (which raises on non-zero exit) rather than `subprocess.run`, meaning a failed Docker check will raise an exception rather than silently returning an error string.
- Connect timeout is **3 seconds**, matching `cluster_temps.py`.

### `cluster-health.yml` (Ansible Playbook)

A straightforward Ansible playbook targeting `hosts: all` with `gather_facts: yes`. It performs three checks sequentially on every node:

| Task | Command | Output |
|------|---------|--------|
| System uptime | `uptime` | Displays current uptime string |
| Disk usage | `df -h` | Full filesystem usage table |
| Memory usage | `free -h` | RAM and swap usage summary |

All tasks use `changed_when: false` since they are read-only diagnostics. Results are displayed via Ansible's `debug` module. This playbook serves as a complementary, Ansible-native alternative to the Python tools — useful when you want results integrated into an Ansible run or CI pipeline rather than the lab-runner framework.

---

## 3. How It Is Deployed & Wired Together

### Inventory-Driven Architecture

Everything hinges on `~/lab-runner/inventory.json`. This file contains a `"nodes"` array where each entry provides:

| Field | Example | Used By |
|-------|---------|---------|
| `ip` | `192.168.1.x` | All tools (SSH target) |
| `hostname` | `sandbox` | All tools (display label) |
| `init` | `"openrc"` or `"systemd"` | `cluster_health.py` (command selection) |
| `docker` | `true`/`false` | `check_docker.py` (filtering) |

The inventory is populated by a `discover_nodes` routine (referenced in error messages) and serves as the single source of truth for cluster membership.

### Parallel Execution Model

All three Python tools use the same concurrency pattern:

```
ThreadPoolExecutor(max_workers=8)
  └── pool.map(check_one, nodes)   # one SSH connection per node
```

This means up to 8 nodes are checked simultaneously. Each SSH session is independent, with its own timeout, so a slow or dead node won't block the entire sweep. Results are collected as a list of formatted strings and joined with newlines.

### SSH Configuration Summary

| Tool | User | Key Path | Connect Timeout | Subprocess Timeout |
|------|------|----------|-----------------|-------------------|
| `cluster_health.py` | `maynard` (hardcoded) | Default SSH agent | 2s | 10s |
| `cluster_temps.py` | `maynard` (hardcoded) | Default SSH agent | 3s | 10s |
| `check_docker.py` | From `config.SSH_USER` | Explicit (`SSH_KEY_PATH`) | 3s | Not specified |

### Integration with the Lab-Runner Framework

Each tool declares `TOOL_NAME` and `TOOL_DESC` constants, and exposes a `run(**kwargs)` function. This is the lab-runner framework's plugin contract — the framework discovers these modules, reads their metadata, and invokes `run()` when an operator triggers a health sweep, temperature check, or Docker audit. The tools themselves are stateless and return plain text, making them composable in larger reports or alerting pipelines.

### Ansible vs. Python Tools

The Ansible playbook (`cluster-health.yml`) and the Python tools serve overlapping but distinct purposes:

- **Python tools** are faster (parallel SSH), more granular (per-service checks, init-system awareness), and integrated into the lab-runner interactive framework.
- **Ansible playbook** is better suited for scheduled/CI runs, leverages Ansible's fact-gathering and inventory system, and produces structured output within Ansible's logging.

Both rely on the same underlying nodes and SSH access model, ensuring consistent coverage regardless of which tooling path is chosen.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 08:24 AM EST.*
