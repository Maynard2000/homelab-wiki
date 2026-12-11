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

Each task registers its output and uses `debug` to display it. The playbook sets `gather_facts: yes` and `changed_when: false` on all commands since they are purely read-only diagnostics.

### Python Tool Suite — `lab-runner/tools/`

These tools are registered in the lab-runner tool registry and can be invoked programmatically (e.g., by an AI assistant or automation harness).

- **`cluster_health.py`** — Runs health probes across all nodes, returning structured health data.
- **`cluster_temps.py`** — Collects temperature readings from cluster nodes.
- **`cluster_uptime.py`** — Gathers uptime information from every node, returning `host: value` pairs.
- **`check_docker.py`** — Checks Docker service status and lists running containers on all nodes. It uses `ThreadPoolExecutor` for concurrent SSH execution. Nodes with `docker: false` in inventory are skipped. The probe command checks `systemctl is-active docker` and, if active, runs `docker ps` to list container ID, name, image, and status.
- **`audit_node.py`** — Performs a deeper per-node audit.

### Topology Aggregator — `topology.py`

This is the glue layer. It calls `cluster_health`, `cluster_temps`, and `cluster_uptime` from the registry, parses their output into structured maps (`health_map`, `temps_map`, `uptime_map`), and can render an SVG visualization of the cluster. If `inventory.json` is missing, it returns a notice SVG prompting node discovery.

---

## 3. How It Is Deployed & Wired Together

### Data Flow

```
inventory.json
      │
      ▼
┌─────────────────────────────────────┐
│  lab-runner tool registry           │
│                                     │
│  cluster_health ──► health_map      │
│  cluster_temps ───► temps_map       │
│  cluster_uptime ──► uptime_map      │
│  check_docker ────► docker status   │
│                                     │
│         topology.py                 │
│    (aggregates + renders SVG)       │
└─────────────────────────────────────┘
      │
      ▼
  Operator / AI assistant
```

### SSH Execution Model

The Python tools use a shared `_exec` module (`run_ssh`) that:

- Connects to each node by IP from `inventory.json`
- Applies configurable timeouts (e.g., `timeout=8`, `connect_timeout=3` for Docker checks)
- Tags each SSH session for logging (e.g., `chk_docker_{host}`)
- Runs probes concurrently via `ThreadPoolExecutor`

### Ansible Execution Model

The playbook is invoked manually:

```bash
ansible-playbook homelab-iac/playbooks/cluster-health.yml
```

It targets `hosts: all` from the Ansible inventory and runs sequentially (no concurrency configured).

### Inventory Dependency

Both layers depend on `inventory.json` (or the Ansible inventory) for node hostnames and IP addresses. The `check_docker.py` tool explicitly checks for `docker: true/false` flags and `ip` fields per node, skipping nodes that lack Docker or have no IP configured.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **SSH** | Secure Shell | The transport protocol used by all Python tools to remotely execute health probes on cluster nodes |
| **SVG** | Scalable Vector Graphics | The output format `topology.py` uses to render a visual cluster dashboard |
| **IaC** | Infrastructure as Code | The Ansible playbook lives in `homelab-iac/`, treating infrastructure checks as version-controlled code |
| **API** | Application Programming Interface | The tool registry pattern exposes each health tool as a callable function with a name and description |
| **JSON** | JavaScript Object Notation | `inventory.json` is the structured data source for node discovery and metadata |
| **YAML** | Yet Another Markup Language | Ansible playbooks are written in YAML, defining tasks and their execution order |
| **CLI** | Command-Line Interface | Both the Ansible playbook and Python tools are invoked from the command line |
| **OOM** | Out of Memory | The `free -h` memory check helps detect nodes approaching OOM conditions |
| **KV** | Key-Value | The uptime parser splits output into `host: value` pairs—a simple key-value mapping |
| **TTL** | Time to Live | SSH connection timeouts (`connect_timeout=3`) act as TTLs, preventing hung probes from blocking the entire sweep |
| **ThreadPool** | Thread Pool Executor | Python's `concurrent.futures.ThreadPoolExecutor` enables parallel SSH probes, reducing total sweep time from sequential minutes to concurrent seconds |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 05:10 AM EST.*
