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

Each task registers its output and uses `debug` to display it. The `changed_when: false` flag ensures the playbook is always read-only and never reports a change.

### Python Tool Suite (`lab-runner/tools/`)

These tools are registered in the lab-runner tool registry and invoked programmatically by the AI agent or operator.

- **`cluster_health.py`** — Runs a composite health sweep (disk, memory, failed services) across all nodes using concurrent SSH via `ThreadPoolExecutor`. Results are parsed into structured sections.
- **`cluster_temps.py`** — Queries CPU and hardware temperatures across nodes. Output is parsed into a temperature map by hostname.
- **`cluster_uptime.py`** — Collects uptime strings from every node. Output is split on `:` to build a `host → uptime` map.
- **`check_docker.py`** — Checks whether the Docker daemon is active (`systemctl is-active docker`) and, if so, lists running containers via `docker ps`. Uses concurrent SSH execution.
- **`audit_node.py`** — Performs a deep-dive audit on a single node (e.g., `sandbox`), inspecting disk usage, Docker state, and service health. Used when a specific node is flagged as problematic.

### Topology Aggregator — `topology.py`

This module pulls results from `cluster_health`, `cluster_temps`, and `cluster_uptime` via the tool registry, parses them into structured maps (`health_map`, `temps_map`, `uptime_map`), and can render an SVG topology view. If `inventory.json` is missing, it returns a placeholder SVG prompting node discovery.

---

## 3. How It Is Deployed and Wired Together

### Data Flow

```
Operator / AI Agent
  │
  ├─► ansible-playbook cluster-health.yml  ──► SSH to all hosts
  │     (ad-hoc, manual)                       (uptime, df, free)
  │
  └─► lab-runner tool registry
        │
        ├─► cluster_health()    ──► ThreadPoolExecutor SSH ──► all nodes
        ├─► cluster_temps()     ──► SSH                     ──► all nodes
        ├─► cluster_uptime()    ──► SSH                     ──► all nodes
        ├─► check_docker()      ──► SSH                     ──► all nodes
        └─► audit_node(host)    ──► SSH                     ──► single node
              │
              ▼
        topology.py  ──► merges maps ──► render_svg()
```

### Key Implementation Details

- **Concurrent SSH**: `check_docker.py` and `cluster_health.py` use `concurrent.futures.ThreadPoolExecutor` to fan out SSH commands to all nodes in parallel, keeping sweep times low even with multiple hosts.
- **Shared SSH helper**: All tools import from `lab-runner/tools/_exec.py`, which provides `run_ssh` and `spool_text` for consistent SSH execution and output capture.
- **Inventory source**: `inventory.json` at `~/lab-runner/inventory.json` is the authoritative node list for the Python tools. The Ansible playbook uses its own inventory (typically `hosts` or `inventory/` in `homelab-iac`).
- **No scheduled execution**: These tools are purely on-demand. There is no cron job or systemd timer wired to run them periodically. The operator or AI agent triggers them as needed.
- **Docker probe command**: `check_docker.py` runs a compound shell command that first checks `systemctl is-active docker`, then conditionally runs `docker ps` only if the daemon is active—avoiding errors on nodes where Docker is not installed or running.

### Typical Workflow

1. Operator asks the AI agent to check cluster health.
2. Agent calls `cluster_health()` → gets disk/memory/service status for all nodes.
3. If a node looks suspicious (e.g., `sandbox` at 85% root), agent calls `audit_node(hostname='sandbox')` for a deep-dive.
4. Agent may also call `cluster_uptime()` to check for recent reboots or crash-loops.
5. `topology.py` can merge all results into a visual SVG dashboard.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **SSH** | Secure Shell | The transport protocol used by all Python tools to execute commands remotely on cluster nodes. |
| **SVG** | Scalable Vector Graphics | The output format of `topology.py`'s `render_svg()` function—a lightweight, resolution-independent image for dashboards. |
| **IaC** | Infrastructure as Code | The Ansible playbook (`cluster-health.yml`) lives in `homelab-iac`, treating health checks as version-controlled, repeatable code. |
| **API** | Application Programming Interface | The lab-runner tool registry acts as an internal API, letting the AI agent invoke health tools by name. |
| **CPU** | Central Processing Unit | Temperature monitoring (`cluster_temps.py`) focuses on CPU thermal health to prevent throttling or hardware damage. |
| **KV** | Key-Value | The uptime and health maps built by `topology.py` are simple key-value structures (`hostname → value`). |
| **OOM** | Out of Memory | Memory checks (`free -h`) help detect OOM conditions before they crash services. |
| **TTL** | Time to Live | Not directly used here, but relevant: these tools have no TTL or caching—every invocation is a fresh, live probe. |
| **ThreadPoolExecutor** | (Python stdlib) | Enables concurrent SSH fan-out across nodes, reducing total sweep time from sequential to near-parallel. |
| **systemd** | System Daemon | `check_docker.py` uses `systemctl is-active` to query systemd for Docker daemon status. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 12:07 AM EST.*
