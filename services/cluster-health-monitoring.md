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

Each task uses `changed_when: false` so the playbook is purely read-only and never reports a "changed" state. Results are displayed via `debug` messages.

### Python Tool Suite — `lab-runner/tools/`

These tools are registered in the lab-runner tool registry and invoked programmatically (e.g., by the AI assistant or the operator). They use **concurrent SSH** via `ThreadPoolExecutor` for speed.

- **`cluster_health.py`** — Runs a composite health probe across all nodes, returning structured health data.
- **`cluster_temps.py`** — Queries CPU/thermal sensors across nodes.
- **`cluster_uptime.py`** — Collects uptime strings per node, parsed into a `{hostname: uptime}` map.
- **`check_docker.py`** — Checks whether the Docker daemon is active on each node and, if so, lists running containers with ID, name, image, and status. Nodes with `docker: false` in inventory are skipped gracefully.
- **`audit_node.py`** — Performs a deeper single-node audit (services, disk, config).

### Topology Aggregator — `topology.py`

This is the **glue layer**. It calls `cluster_health`, `cluster_temps`, and `cluster_uptime` from the registry, parses their raw output into structured maps (`health_map`, `temps_map`, `uptime_map`), and can render an **SVG dashboard** showing live cluster status. If `inventory.json` is missing, it returns a placeholder SVG prompting node discovery.

---

## 3. How It Is Deployed and Wired Together

### Data Flow

```
inventory.json
      │
      ▼
┌─────────────────────────────────────┐
│  lab-runner tool registry           │
│                                     │
│  cluster_health ──┐                │
│  cluster_temps  ──┼── topology.py ──► SVG / JSON output
│  cluster_uptime ──┘                │
│  check_docker (standalone)         │
│  audit_node (standalone)           │
└─────────────────────────────────────┘
```

### SSH Execution Model

All Python tools use a shared `_exec` module providing:

- **`run_ssh(ip, command, timeout, connect_timeout, tag)`** — Executes a shell command on a remote node over SSH with configurable timeouts.
- **`spool_text`** — Buffers output for structured parsing.
- **`ThreadPoolExecutor`** — Runs probes against multiple nodes concurrently, keeping total wall-clock time low even with many nodes.

### Docker Check Probe

The `check_docker.py` tool runs a single compound shell command per node:

- Checks `systemctl is-active docker` to determine daemon status.
- If active, runs `docker ps` with a formatted table output (ID, Names, Image, Status).
- Respects the `docker` boolean flag in `inventory.json`—nodes not running Docker are skipped.

### Ansible Deployment

The playbook is run manually:

```bash
ansible-playbook homelab-iac/playbooks/cluster-health.yml
```

It requires no special roles or templates—just SSH access to all inventory hosts and standard Python on the control node.

### Inventory Dependency

Both layers depend on `inventory.json` (or the Ansible inventory) for node hostnames, IP addresses, and capability flags (e.g., `docker: true/false`). The topology aggregator reads this file directly via `INV_JSON.exists()`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **SSH** | Secure Shell | The transport protocol used by all Python tools to execute remote commands on cluster nodes concurrently. |
| **SVG** | Scalable Vector Graphics | The output format of `topology.py`'s dashboard renderer—resolution-independent and embeddable in browsers. |
| **JSON** | JavaScript Object Notation | The format of `inventory.json` and structured output from tools; the canonical data interchange format across the lab. |
| **IaC** | Infrastructure as Code | The Ansible playbook lives in `homelab-iac/`, treating cluster health checks as version-controlled, repeatable code. |
| **API** | Application Programming Interface | The tool registry acts as an internal API, letting `topology.py` call health tools by name without hardcoding paths. |
| **CPU** | Central Processing Unit | Temperature probes (`cluster_temps.py`) monitor CPU thermal sensors to prevent overheating. |
| **OOM** | Out of Memory | The `free -h` memory check in the Ansible playbook helps detect conditions that could lead to OOM kills. |
| **TTL** | Time to Live | SSH connection timeouts (`connect_timeout=3`) act as a TTL, preventing hung probes from blocking the entire sweep. |
| **KV** | Key-Value | The uptime map (`{hostname: uptime_string}`) is a simple key-value structure used by the topology renderer. |
| **RAG** | Retrieval-Augmented Generation | These health tools are registered in the lab-runner tool registry, making them available for the AI assistant to invoke during RAG-augmented conversations about cluster status. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 01:25 AM EST.*
