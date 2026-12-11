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

Each task uses `changed_when: false` to keep the run idempotent and avoid false "changed" reports. Results are registered into variables and displayed via `debug` messages.

### Python Tool Suite (`lab-runner/tools/`)

These tools are registered in the lab-runner tool registry and can be invoked programmatically by the AI harness or manually.

- **`cluster_health.py`** — Runs a composite health sweep (disk, memory, failed services) across all nodes using concurrent SSH via `ThreadPoolExecutor`. Output is parsed into structured sections for downstream consumption.
- **`cluster_temps.py`** — Queries CPU/thermal sensors across nodes to surface overheating or fan issues.
- **`cluster_uptime.py`** — Collects uptime strings from every node, returning a simple `hostname: uptime` mapping.
- **`check_docker.py`** — Checks whether the Docker daemon is active (`systemctl is-active docker`) on each node and lists running containers via `docker ps`. Uses concurrent SSH for speed.
- **`audit_node.py`** — Performs a deep-dive audit on a single named node (e.g., `sandbox`), inspecting root filesystem usage, `/var` consumption, Docker image reclaimable space, and container state.

### Topology Aggregator — `topology.py`

This module pulls results from `cluster_health`, `cluster_temps`, and `cluster_uptime` via the tool registry, parses their output into structured maps (`health_map`, `temps_map`, `uptime_map`), and can render an SVG topology diagram. It reads `inventory.json` for node discovery and gracefully handles missing inventory with a placeholder SVG notice.

---

## 3. How It Is Deployed and Wired Together

### Data Flow

```
lab-runner (tool registry)
  ├── cluster_health()  ──SSH──▶  all nodes
  ├── cluster_temps()   ──SSH──▶  all nodes
  ├── cluster_uptime()  ──SSH──▶  all nodes
  └── topology.py       ◀── aggregates parsed output
                              └──▶ renders SVG or structured JSON
```

### Key Wiring Details

- **SSH execution**: Python tools use a shared `_exec` module (`run_ssh`, `spool_text`) that opens concurrent SSH sessions via `ThreadPoolExecutor`, enabling parallel checks across the cluster without sequential bottlenecks.
- **Tool registry**: Each tool declares a `TOOL_NAME` and `TOOL_DESC`, making them discoverable and callable by the AI harness or operator.
- **Inventory source**: `inventory.json` in `~/lab-runner/` is the authoritative node list. `topology.py` reads it directly; the Ansible playbook uses the standard Ansible inventory.
- **No persistent daemon**: These are pull-based, on-demand tools. There is no systemd timer or cron job auto-triggering health sweeps—they fire when the operator or harness requests them.

### Typical Usage Patterns

- **Quick sweep**: Run `ansible-playbook cluster-health.yml` for a fast, human-readable overview.
- **Programmatic audit**: Invoke `cluster_health()` or `audit_node(hostname='sandbox')` through the lab-runner harness for structured output and follow-up actions.
- **Topology view**: Call `topology.py`'s render function to produce an SVG dashboard of the cluster state.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **SSH** | Secure Shell | The transport protocol all Python health tools use to reach nodes concurrently |
| **SVG** | Scalable Vector Graphics | Output format for the topology dashboard rendered by `topology.py` |
| **JSON** | JavaScript Object Notation | Format of `inventory.json` and structured tool output |
| **IaC** | Infrastructure as Code | The Ansible playbook lives in `homelab-iac/`, treating cluster checks as version-controlled code |
| **API** | Application Programming Interface | The tool registry acts as an internal API the harness calls to invoke health checks |
| **YAML** | Yet Another Markup Language | Format of the Ansible `cluster-health.yml` playbook |
| **CPU** | Central Processing Unit | `cluster_temps.py` monitors CPU thermal sensors to catch overheating |
| **RAM** | Random Access Memory | `free -h` and `cluster_health.py` check memory pressure across nodes |
| **KV** | Key-Value | The uptime map (`hostname: value`) is a simple KV structure used by topology |
| **TTL** | Time To Live | Not currently used, but relevant if health data is cached—stale results could mask failures |
| **OOM** | Out of Memory | A condition `cluster_health.py` helps detect by flagging memory pressure before the kernel's OOM killer fires |
| **Daemon** | Device and Control Module (background process) | Notably absent here—health checks are on-demand, not a persistent background service |
| **Cron** | Time-based job scheduler | Not used for health sweeps; tools are invoked manually or by the harness |
| **Systemd** | Linux service manager | Referenced by `check_docker.py` to verify Docker service state via `systemctl` |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 04:28 PM EST.*
