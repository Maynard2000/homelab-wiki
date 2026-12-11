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

Each task uses `changed_when: false` so the playbook never reports a state change—purely read-only diagnostics. Results are displayed via `debug` messages.

### Python Tool Suite — `lab-runner/tools/`

These tools are registered in the lab-runner tool registry and invoked programmatically (e.g., by the AI assistant or the operator). They share a common pattern:

- **`cluster_health.py`** — Runs health probes across all nodes concurrently via SSH. Returns structured health data (disk, memory, failed services).
- **`cluster_temps.py`** — Queries CPU/hardware temperatures across all nodes.
- **`cluster_uptime.py`** — Collects uptime strings from every node.
- **`check_docker.py`** — Checks whether Docker is active on each node and lists running containers. It respects a `docker` flag in `inventory.json`—nodes with `"docker": false` are skipped. Uses `ThreadPoolExecutor` for concurrent SSH with an 8-second timeout.
- **`audit_node.py`** — Performs a deeper single-node audit (services, packages, config).

### Topology Aggregator — `topology.py`

This is the **glue layer**. It calls `cluster_health`, `cluster_temps`, and `cluster_uptime` from the registry, parses their output into structured maps (`health_map`, `temps_map`, `uptime_map`), and can render an **SVG dashboard** showing live cluster status. If `inventory.json` is missing, it returns a placeholder SVG prompting node discovery.

---

## 3. How It Is Deployed & Wired Together

### Data Flow

```
inventory.json
      │
      ▼
┌─────────────────────────────┐
│  lab-runner tool registry   │
│  (cluster_health, temps,    │
│   uptime, check_docker)     │
└──────────┬──────────────────┘
           │ concurrent SSH
           ▼
   ┌───────────────────┐
   │  All cluster nodes │
   │  (systemctl, df,   │
   │   free, sensors,   │
   │   docker ps)       │
   └───────────────────┘
           │
           ▼
   topology.py aggregates
   → SVG render / JSON output
```

### SSH Execution Model

All Python tools use a shared `_exec.py` module providing:

- `run_ssh(ip, command, timeout, connect_timeout, tag)` — Executes a remote command over SSH with configurable timeouts.
- `spool_text` — Buffers output for structured parsing.

The `check_docker.py` probe command is a good example of the pattern:

```bash
st=$(systemctl is-active docker 2>/dev/null || echo inactive)
echo "Docker Status: $st"
if [ "$st" = "active" ]; then
  docker ps --format 'table {{.ID}}\t{{.Names}}\t{{.Image}}\t{{.Status}}'
fi
```

### Inventory-Driven Design

`inventory.json` is the single source of truth for node metadata (hostname, IP, role flags like `docker`). Both the Ansible playbook and Python tools derive their target list from this file. The Ansible side uses its own inventory format, but the Python tools read `inventory.json` directly.

### Invocation Paths

| Path | Trigger | Output |
|------|---------|--------|
| `ansible-playbook cluster-health.yml` | Manual/operator | Debug stdout per host |
| Lab-runner tool call | AI assistant or CLI | Structured text/JSON |
| `topology.py` | Dashboard render | SVG or aggregated maps |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **SSH** | Secure Shell | The transport protocol all Python health tools use to reach nodes remotely |
| **SVG** | Scalable Vector Graphics | The output format `topology.py` renders for the visual cluster dashboard |
| **JSON** | JavaScript Object Notation | Format of `inventory.json` and structured tool output |
| **CLI** | Command-Line Interface | One of the invocation paths for lab-runner tools |
| **IaC** | Infrastructure as Code | Ansible playbooks live in `homelab-iac/`, treating infra config as versioned code |
| **API** | Application Programming Interface | The tool registry acts as an internal API the AI assistant calls |
| **TTL** | Time To Live | Relevant to SSH connection timeouts (8s probe, 3s connect) |
| **OOM** | Out of Memory | The `free -h` memory check helps detect OOM risk before it crashes services |
| **KV** | Key-Value | `inventory.json` stores node metadata as key-value pairs per host |
| **Registry** | Tool Registry | The Python dict in lab-runner that maps tool names to callable functions—enables dynamic dispatch |
| **ThreadPoolExecutor** | — | Python stdlib class enabling concurrent SSH across nodes without blocking |
| **systemd** | System Daemon | Linux init/service manager; `systemctl is-active` checks service state |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 08:54 AM EST.*
