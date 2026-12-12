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

Each task registers its output and prints it via `debug`. The playbook uses `gather_facts: yes` so Ansible also collects OS-level facts (kernel, OS family, etc.) before running the checks. It is **read-only**—no state is changed (`changed_when: false` on every task).

### Python Tool Suite (inside `lab-runner`)

These tools are registered in the lab-runner tool registry and invoked programmatically (e.g., by the AI assistant or operator commands). They use **concurrent SSH** via `ThreadPoolExecutor` to fan out probes across all nodes simultaneously.

- **`cluster_health.py`** — Runs a composite health sweep (disk, memory, failed systemd units, temperatures) across all nodes. Output is structured into parseable sections.
- **`cluster_temps.py`** — Probes CPU/system temperatures on every node. Used by `topology.py` to render thermal status.
- **`cluster_uptime.py`** — Collects uptime strings from all nodes. Output is parsed into a `{hostname: uptime}` map.
- **`check_docker.py`** — Checks whether the Docker daemon is active (`systemctl is-active docker`) and lists running containers (`docker ps`) on each node. Uses `run_ssh` and `spool_text` from the internal `_exec` module.
- **`audit_node.py`** — Performs a deep-dive audit on a single node (e.g., `sandbox`), examining root filesystem usage, Docker image reclaimable space, and service state. Useful for root-cause analysis when a node is flagged unhealthy.

### Topology Aggregator — `topology.py`

This module pulls results from `cluster_health`, `cluster_temps`, and `cluster_uptime` via the tool registry, parses their output into structured maps, and can render an **SVG topology diagram** showing live cluster state. It reads `inventory.json` for node discovery. If no inventory file exists, it renders a placeholder SVG prompting node discovery.

---

## 3. How It Is Deployed & Wired Together

### Data Flow

```
Operator / AI Assistant
        │
        ▼
  lab-runner tool registry
        │
        ├──► cluster_health.py ──► SSH fan-out ──► all nodes
        ├──► cluster_temps.py  ──► SSH fan-out ──► all nodes
        ├──► cluster_uptime.py ──► SSH fan-out ──► all nodes
        ├──► check_docker.py   ──► SSH fan-out ──► all nodes
        └──► audit_node.py     ──► SSH (single) ──► target node
                    │
                    ▼
              topology.py
         (aggregates + renders SVG)
```

### Key Implementation Details

- **SSH execution**: All Python tools use `run_ssh` from `lab-runner/tools/_exec.py`, which handles authentication and connection pooling. `ThreadPoolExecutor` enables parallel probing—critical for fast sweeps across the cluster.
- **Output parsing**: `topology.py` uses `parse_sections()` to split multi-node output into per-host dictionaries. Uptime output is split on `:` to build a `{host: value}` map.
- **Inventory source**: `inventory.json` at `~/lab-runner/inventory.json` is the single source of truth for node hostnames and IPs. The Ansible playbook uses its own inventory (typically `hosts` or `inventory.ini` in `homelab-iac/`).
- **No persistent daemon**: These are **pull-based, on-demand** tools. There is no systemd timer, cron job, or Prometheus exporter. Health checks run when explicitly invoked.

### Ansible Invocation

```bash
ansible-playbook -i homelab-iac/inventory homelab-iac/playbooks/cluster-health.yml
```

This runs the three-check sweep (uptime, disk, memory) against every host in the Ansible inventory and prints results to stdout.

### Python Tool Invocation

Tools are called through the lab-runner registry by name (e.g., `cluster_health()`, `check_docker()`). The AI assistant or operator triggers them conversationally. Results are returned as structured text that can be parsed or displayed directly.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **SSH** | Secure Shell | The transport protocol used by all Python health tools to remotely execute commands on cluster nodes. |
| **SVG** | Scalable Vector Graphics | The output format of `topology.py`—a resolution-independent image rendered in the browser showing cluster state. |
| **IaC** | Infrastructure as Code | The Ansible playbook lives in `homelab-iac/`, treating cluster health checks as declarative, version-controlled code. |
| **API** | Application Programming Interface | The tool registry acts as an internal API, letting the AI assistant invoke health tools by name. |
| **CPU** | Central Processing Unit | Temperature probes (`cluster_temps.py`) target CPU thermal sensors to detect overheating. |
| **OS** | Operating System | `gather_facts: yes` in Ansible collects OS-level information before running health checks. |
| **KV** | Key-Value | The parsed output maps (e.g., `{hostname: uptime}`) are simple key-value structures used for aggregation. |
| **RAG** | Retrieval-Augmented Generation | The health tool outputs feed into the RAG pipeline so the AI assistant can reason about cluster state. |
| **systemd** | System Daemon (service manager) | `check_docker.py` queries `systemctl is-active` to verify the Docker daemon is running. |
| **Docker** | Docker (container runtime) | Container status is a key health signal—stopped containers often indicate service failures. |
| **Fan-out** | Concurrent parallel execution | The `ThreadPoolExecutor` pattern where one command is sent to many nodes simultaneously for speed. |
| **Daemon** | Background service process | A long-running background process (like Docker or systemd services) whose state is monitored. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 03:57 AM EST.*
