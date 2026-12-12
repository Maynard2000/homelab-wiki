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

Each task registers its output and uses `debug` to print it. The playbook sets `gather_facts: yes` so Ansible collects OS-level facts before running tasks, and `changed_when: false` on every command to prevent false-positive change reports.

### Python Tool Suite (lab-runner)

These tools are registered in the lab-runner tool registry and invoked programmatically by the AI agent or operator. They use **concurrent SSH** (via `ThreadPoolExecutor`) to probe all nodes in parallel.

- **`cluster_health.py`** — Runs a composite health sweep (disk, memory, failed services) across all nodes. Output is parsed into structured sections by `topology.py`.
- **`cluster_temps.py`** — Queries CPU/system temperatures on each node. Output is parsed into a temperature map.
- **`cluster_uptime.py`** — Collects uptime strings from every node. Output is split on `:` to build a `{host: uptime}` map.
- **`check_docker.py`** — Checks whether the Docker daemon is active (`systemctl is-active docker`) and, if so, lists running containers via `docker ps`. Uses `ThreadPoolExecutor` for parallel SSH execution across nodes.
- **`audit_node.py`** — Performs a deep-dive audit on a single named node (e.g., `sandbox`). Used when a specific node shows issues and needs root-cause analysis.

### Topology Aggregator — `topology.py`

This is the glue layer. It calls `cluster_health`, `cluster_temps`, and `cluster_uptime` from the registry, parses their raw text output into structured maps (`health_map`, `temps_map`, `uptime_map`), and returns a combined dictionary. It also provides an `render_svg()` function that reads `inventory.json` and generates an SVG topology diagram. If `inventory.json` is missing, it returns a placeholder SVG prompting node discovery.

---

## 3. How It Is Deployed and Wired Together

### Deployment Model

All tools live in the `lab-runner` repository and are registered in the tool registry at import time. There is no separate systemd unit or cron job—invocation is **on-demand** through:

1. **AI agent tool calls** — The lab-runner agent calls tools like `cluster_health()` or `audit_node(hostname='sandbox')` during conversation.
2. **Manual Ansible execution** — `ansible-playbook homelab-iac/playbooks/cluster-health.yml` for ad-hoc sweeps.

### Data Flow

```
Operator / AI Agent
        │
        ▼
  lab-runner tool registry
        │
        ├──► cluster_health.py ──► SSH to all nodes ──► raw text
        ├──► cluster_temps.py  ──► SSH to all nodes ──► raw text
        ├──► cluster_uptime.py ──► SSH to all nodes ──► raw text
        │
        ▼
    topology.py
    (parse_sections, build maps)
        │
        ▼
  Structured health/temps/uptime dicts
  + SVG topology render
```

### Key Implementation Details

- **Parallel SSH**: `check_docker.py` and other tools use `concurrent.futures.ThreadPoolExecutor` to SSH into all nodes simultaneously, keeping sweep times low.
- **Docker probe command**: The shell one-liner in `check_docker.py` first checks `systemctl is-active docker`, then conditionally runs `docker ps` only if the daemon is active—avoiding errors on nodes without Docker.
- **Output parsing**: `topology.py` uses `parse_sections()` for health data and simple `split(":", 1)` for uptime lines, converting flat text into keyed dictionaries.
- **Inventory dependency**: `topology.py` reads `~/lab-runner/inventory.json` for node discovery. If absent, it returns a notice SVG rather than failing.

### Recent Hardening (from commits)

Recent commits have focused on **watchdog stall detection** (2-stage stall abort), **ticket deduplication**, and **secret redaction** in outputs—improving reliability when health checks reveal stalled or degraded nodes.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **SSH** | Secure Shell | Protocol used to remotely execute commands on cluster nodes |
| **SVG** | Scalable Vector Graphics | Format for the topology diagram rendered by `topology.py` |
| **IaC** | Infrastructure as Code | The Ansible playbook lives in `homelab-iac/`, treating infra config as code |
| **API** | Application Programming Interface | The tool registry exposes tools as callable functions (APIs) to the agent |
| **CPU** | Central Processing Unit | Temperature monitoring targets CPU thermal health |
| **VM** | Virtual Machine | Nodes in the cluster may be VMs where disk/memory pressure is critical |
| **OOM** | Out of Memory | Memory checks (`free -h`) help detect OOM conditions before crashes |
| **TTL** | Time To Live | Relevant to DNS/cache entries; uptime checks confirm nodes haven't rebooted (resetting TTLs) |
| **ThreadPoolExecutor** | — | Python class enabling parallel SSH probes across nodes simultaneously |
| **systemd** | System Daemon | Linux init system; `systemctl is-active` checks service state |
| **Docker** | — | Container runtime; `check_docker.py` verifies daemon status and running containers |
| **Ansible** | — | Automation engine; runs the `cluster-health.yml` playbook across all inventory hosts |
| **Registry** | Tool Registry | The lab-runner pattern where tools self-register by name for agent invocation |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 06:59 PM EST.*
