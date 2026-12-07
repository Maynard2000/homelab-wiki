# Cluster Operations & Monitoring Scripts

## Overview

The homelab maintains a suite of operational scripts and Ansible playbooks for monitoring cluster health, temperature sensors, and Docker container status across all nodes. These tools live primarily in the `lab-runner/tools/` directory and are orchestrated through a shared node inventory, enabling fast, parallel diagnostics without manual SSH into each machine.

---

## 1. What Is Installed & Configured

| Component | Location | Purpose |
|-----------|----------|---------|
| `cluster_health.py` | `lab-runner/tools/` | Role-aware health check across all nodes |
| `cluster_temps.py` | `lab-runner/tools/` | Temperature sensor readings from all nodes |
| `check_docker.py` | `lab-runner/tools/` | Docker service status and running containers |
| `cluster-health.yml` | `homelab-iac/playbooks/` | Ansible playbook for uptime, disk, and memory checks |
| `inventory.json` | `~/lab-runner/` | Central node registry (IPs, hostnames, init system, Docker flag) |

All Python tools share a common pattern: they read `~/lab-runner/inventory.json`, fan out SSH connections in parallel using `concurrent.futures.ThreadPoolExecutor` (max 8 workers), and return formatted text results.

---

## 2. What Each Service/Component Does

### `cluster_health.py`

Performs a fast, role-aware health check. For each node in the inventory it:

- **Detects the init system** — if a node uses OpenRC (`init: "openrc"`), it runs `rc-status --crashed`; otherwise it runs `systemctl --failed --no-legend` to find failed systemd units.
- **Checks disk usage** — runs `df -hP` against `/`, `/boot`, `/boot/efi`, and `/boot/firmware`, deduplicates by filesystem, filters out tmpfs/devtmpfs entries.
- **Handles ephemeral nodes gracefully** — if the node named `sandbox` is unreachable, it reports "offline (ephemeral sandbox)" instead of a hard failure.

SSH connections use `BatchMode=yes` (no interactive prompts), a 2-second connect timeout, and a 10-second overall subprocess timeout. The SSH user is `maynard`.

### `cluster_temps.py`

Reads temperature sensors from every node. It constructs a shell command (joined checks), SSHes into each node as `maynard@{ip}` with a 3-second connect timeout, and returns the sensor output or "no sensor data" if nothing is reported.

### `check_docker.py`

Checks whether Docker is active on each node and lists running containers. It uses a configurable `SSH_USER` and `SSH_KEY_PATH` imported from a `config` module (rather than hardcoding credentials). The core command is:

```
systemctl is-active docker
```

This provides a quick yes/no on Docker daemon health across the fleet.

### `cluster-health.yml` (Ansible Playbook)

A declarative alternative for when you want richer output or are working within the Ansible workflow. It targets `hosts: all`, gathers facts, and runs three checks:

1. **System uptime** — `uptime` command
2. **Disk usage** — `df -h`
3. **Memory usage** — `free -h`

Each result is registered and displayed via the `debug` module. All tasks use `changed_when: false` since they are purely informational.

---

## 3. How It Is Deployed & Wired Together

### Node Inventory (`~/lab-runner/inventory.json`)

This is the single source of truth for cluster membership. Each node entry contains:

| Field | Description |
|-------|-------------|
| `ip` | Node IP address |
| `hostname` | Human-readable name |
| `init` | Init system (`openrc` or `systemd`) |
| `docker` | Boolean — whether Docker is expected on this node |

The inventory is populated by a `discover_nodes` tool (referenced in error messages). All three Python tools depend on this file existing; they bail out with a clear message if it's missing.

### SSH Connectivity

All tools connect as user `maynard` over SSH with:

- **BatchMode=yes** — prevents password prompts; relies on key-based auth
- **ConnectTimeout** — 2–3 seconds to avoid hanging on dead nodes
- **Subprocess timeout** — 10 seconds total per node

The `check_docker.py` tool additionally uses an explicit `SSH_KEY_PATH` from its config module, suggesting it supports non-default key locations.

### Parallel Execution

All Python tools use `ThreadPoolExecutor(max_workers=8)` to check up to 8 nodes simultaneously. This keeps the full cluster sweep fast even with a dozen nodes — worst case is roughly two rounds of 10-second timeouts.

### Execution Model

These tools are designed to be called by the `lab-runner` system (likely an AI agent or automation framework). Each exposes a `run(**kwargs) -> str` function that returns formatted text. The `TOOL_NAME` and `TOOL_DESC` constants suggest they are registered as callable tools in a tool registry, discoverable by the runner.

### Ansible Integration

The `cluster-health.yml` playbook lives in `homelab-iac/playbooks/` and is run via `ansible-playbook`. It complements the Python tools by providing a more structured, fact-gathering approach when deeper system introspection is needed.

### Data Flow Summary

```
inventory.json (node list)
        │
        ▼
┌─────────────────────┐
│  Python Tool (run()) │
│  ThreadPoolExecutor  │
└─────────┬───────────┘
          │ SSH (parallel, 8 workers)
          ▼
   ┌──────────────┐
   │  Node (maynard@ip)  │
   │  systemctl / df / sensors  │
   └──────────────┘
          │
          ▼
   Formatted text output
```

This architecture keeps the monitoring layer stateless and fast — no agents on the nodes, no databases, just SSH and structured output.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 11:32 PM EST.*
