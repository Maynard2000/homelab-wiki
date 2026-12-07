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

Reads temperature sensor data from every node. It follows the same parallel fan-out pattern via `ThreadPoolExecutor(max_workers=8)`. Each node is queried over SSH using `BatchMode=yes` with a **3-second** connect timeout and a **10-second** subprocess timeout, connecting as `maynard@<ip>`. If no sensor data is returned, the tool reports `"no sensor data"` rather than failing. Results are formatted per-node with a header line showing hostname and IP.

### `check_docker.py`

Checks the Docker service status and lists running containers across all cluster nodes. Unlike the other two tools, it imports `SSH_USER` and `SSH_KEY_PATH` from a shared `config` module, meaning it uses an explicit SSH key path rather than relying solely on the default SSH agent. It runs `systemctl is-active docker` on each node to determine whether the Docker daemon is running. It reads the same `inventory.json` file and iterates over nodes sequentially (no parallel executor is used in the visible code).

### `cluster-health.yml` (Ansible Playbook)

A straightforward Ansible playbook targeting `hosts: all` with `gather_facts: yes`. It runs three tasks sequentially on every node:

1. **Uptime** — executes `uptime` and displays the result.
2. **Disk usage** — executes `df -h` and displays the output.
3. **Memory usage** — executes `free -h` and displays the output.

All tasks use `changed_when: false` to ensure the playbook is idempotent and never reports a change. This serves as a complementary, Ansible-native health check that can be run independently of the Python tooling.

---

## 3. How It Is Deployed & Wired Together

### Inventory as the Single Source of Truth

Every tool depends on `~/lab-runner/inventory.json`. This file contains a `"nodes"` array where each entry provides:

| Field | Used By | Purpose |
|-------|---------|---------|
| `ip` | All tools | SSH target address |
| `hostname` | All tools | Display label in output |
| `init` | `cluster_health.py` | Determines whether to use OpenRC or systemd commands |
| `docker` | `check_docker.py` | Indicates whether a node runs Docker |

If `inventory.json` does not exist, the Python tools bail out early with the message `"inventory.json not found. Run discover_nodes first."`, indicating a companion discovery step populates this file before monitoring can run.

### SSH Connection Details

| Tool | SSH User | Connect Timeout | Subprocess Timeout | Auth Method |
|------|----------|-----------------|--------------------|-------------|
| `cluster_health.py` | `maynard` | 2 s | 10 s | `BatchMode=yes` (agent/default keys) |
| `cluster_temps.py` | `maynard` | 3 s | 10 s | `BatchMode=yes` (agent/default keys) |
| `check_docker.py` | `SSH_USER` (from config) | 3 s | default | Explicit key via `-i {SSH_KEY_PATH}` |

The slight differences in timeout values and auth methods reflect independent evolution of each script. `check_docker.py` is the most explicit about authentication, requiring a configured key path.

### Execution Model

The Python tools are **not** standalone CLI scripts. Each exposes a `run(**kwargs) -> str` function, designed to be imported and called by the lab-runner orchestration framework. The framework likely invokes these tools on demand (via chat command or scheduled job), collects the returned string, and presents it to the operator. The parallel execution via `ThreadPoolExecutor` ensures that even with many nodes, total wall-clock time stays bounded by the slowest single SSH connection (capped at 10 seconds).

### Data Flow Summary

```
inventory.json
       │
       ▼
┌─────────────────────┐
│  lab-runner framework│
│  calls run(**kwargs) │
└────────┬────────────┘
         │ parallel SSH (ThreadPoolExecutor, 8 workers)
         ▼
┌──────────────────────────────────────┐
│  Node 1   Node 2   Node 3   ...     │
│  (systemd/OpenRC) commands executed  │
│  df, sensors, systemctl is-active    │
└──────────────────────────────────────┘
         │
         ▼
   Formatted text output returned
   to the caller (chat/UI)
```

### Relationship Between Python Tools and Ansible

The Ansible playbook (`cluster-health.yml`) serves a different operational context — it is run manually or via CI/CD when a broader infrastructure audit is needed. It provides uptime and memory data that the Python tools do not cover. The Python tools are optimized for **speed and parallelism** (sub-10-second full-cluster checks), while the Ansible playbook is optimized for **breadth and idempotency** in a traditional infrastructure-as-code workflow. Both coexist without conflict, reading from the same node set but using different execution engines.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 06:09 AM EST.*
