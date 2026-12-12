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
| Python tool | `cluster_uptime.py` | `lab-runner/tools/` |
| Python tool | `audit_node.py` | `lab-runner/tools/` |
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

Each task registers its output and uses `debug` to display it. The playbook sets `gather_facts: yes` and `changed_when: false` on all tasks since they are purely read-only diagnostics.

### Python Tool Suite (lab-runner)

These tools live in `lab-runner/tools/` and are registered in the lab-runner tool registry so the AI assistant (or operator) can invoke them programmatically:

- **`cluster_health.py`** — Runs a composite health sweep (disk, memory, failed services) across all nodes using concurrent SSH. Returns structured sections that `topology.py` can parse.
- **`cluster_temps.py`** — Queries hardware temperature sensors (e.g., `sensors` command) on each node. Returns per-host temperature readings.
- **`cluster_uptime.py`** — Collects uptime strings from every node, returning a simple `hostname: uptime` mapping.
- **`check_docker.py`** — Checks whether the Docker daemon is active on each node via `systemctl is-active docker`, then lists running containers with `docker ps`. Uses `ThreadPoolExecutor` for concurrent SSH execution across the cluster.
- **`audit_node.py`** — Performs a deep-dive audit on a single named node (disk breakdown, Docker image reclaim, service status). Used when a specific node is flagged as problematic.

### Topology Aggregator — `topology.py`

`topology.py` pulls results from `cluster_health`, `cluster_temps`, and `cluster_uptime` via the tool registry, parses their output into structured maps (`health_map`, `temps_map`, `uptime_map`), and can render an SVG status dashboard. It reads `inventory.json` for node discovery and gracefully handles missing inventory with a notice SVG.

---

## 3. How It Is Deployed and Wired Together

### Data Flow

```
Operator / AI Assistant
        │
        ▼
  lab-runner tool registry
        │
        ├──► cluster_health.py ──► SSH (concurrent) ──► all nodes
        ├──► cluster_temps.py  ──► SSH ──► all nodes
        ├──► cluster_uptime.py ──► SSH ──► all nodes
        ├──► check_docker.py   ──► SSH (ThreadPool) ──► all nodes
        └──► audit_node.py     ──► SSH ──► single node
                    │
                    ▼
              topology.py (aggregates + renders SVG)
```

### Key Implementation Details

- **Concurrent SSH**: `check_docker.py` uses `concurrent.futures.ThreadPoolExecutor` to fan out SSH probes to all nodes simultaneously, keeping total wall-clock time low even with many hosts.
- **Shared SSH helper**: All tools import from `tools/_exec.py` which provides `run_ssh` and `spool_text` utilities for consistent SSH execution and output capture.
- **Tool registration**: Each tool defines `TOOL_NAME` and `TOOL_DESC` constants, making them discoverable by the lab-runner harness and callable by the AI assistant during diagnostic conversations.
- **Inventory source**: `inventory.json` at `~/lab-runner/inventory.json` is the single source of truth for node hostnames and IPs. `topology.py` reads this file directly.
- **No persistent daemon**: These are pull-based, on-demand tools. There is no systemd timer or cron job pushing periodic checks—invocation is always triggered by the operator or the AI harness.

### Ansible Execution Path

When invoked manually:

```bash
ansible-playbook -i <inventory> homelab-iac/playbooks/cluster-health.yml
```

This connects to all hosts defined in the Ansible inventory, runs the three diagnostic commands, and prints results to stdout. It is useful for a quick human-readable sweep without going through the lab-runner tool registry.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **SSH** | Secure Shell | The transport protocol used by all Python tools to execute commands remotely on cluster nodes |
| **SVG** | Scalable Vector Graphics | Output format for `topology.py`'s rendered dashboard—resolution-independent and embeddable in web UIs |
| **JSON** | JavaScript Object Notation | Format of `inventory.json`, the node discovery file that all tools reference for host lists |
| **YAML** | Yet Another Markup Language | Format of Ansible playbooks like `cluster-health.yml` |
| **API** | Application Programming Interface | The tool registry acts as an internal API that the AI assistant calls to invoke health checks |
| **IaC** | Infrastructure as Code | Ansible playbooks in `homelab-iac/` represent the IaC layer—health checks are version-controlled alongside all other infrastructure definitions |
| **ThreadPool** | Thread Pool (Executor) | Python's `concurrent.futures.ThreadPoolExecutor` enables parallel SSH probes, reducing total diagnostic time from sequential to concurrent |
| **systemd** | System Daemon | Linux init/service manager; `check_docker.py` queries `systemctl is-active docker` to verify the Docker daemon state |
| **cron** | Computer cron (time-based job scheduler) | Not currently used for health checks, but a common alternative for periodic automation—worth knowing as a future enhancement |
| **daemon** | Device and Action Executer (background service) | A long-running background process; the health tools are explicitly *not* daemons—they run on demand and exit |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 08:18 PM EST.*
