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

Each task registers its output and uses `debug` to display it. The playbook sets `changed_when: false` on all commands since they are read-only diagnostics. It also enables `gather_facts: yes`, so Ansible collects OS-level facts before running tasks.

### Python Tool Suite — `lab-runner/tools/`

These tools are registered in the lab-runner tool registry and invoked programmatically (e.g., by the AI assistant or operator scripts). They use **concurrent SSH** via `ThreadPoolExecutor` to probe all nodes in parallel, making them significantly faster than sequential checks.

- **`cluster_health.py`** — Runs a composite health sweep (uptime, disk, memory, failed systemd units, temperatures) across all nodes. Returns structured output parsed by `topology.py`.
- **`cluster_temps.py`** — Probes hardware temperatures (CPU, disk) on each node. Output is parsed into a temperature map keyed by hostname.
- **`cluster_uptime.py`** — Collects uptime strings from every node. Output is split on `:` to build a `host → uptime` map.
- **`check_docker.py`** — Checks whether the Docker daemon is active (`systemctl is-active docker`) and, if so, lists running containers via `docker ps`. Uses `run_ssh` and `spool_text` from the internal `_exec` module for concurrent execution.
- **`audit_node.py`** — Performs a deep-dive audit on a single named node (e.g., `sandbox`). Used when a specific node shows issues and needs root-cause analysis.

### Topology Aggregator — `topology.py`

This module ties everything together. It calls `cluster_health`, `cluster_temps`, and `cluster_uptime` from the registry, parses their raw output into structured maps (`health_map`, `temps_map`, `uptime_map`), and can render an **SVG topology diagram** from `inventory.json`. If no inventory file exists, it returns a placeholder SVG prompting node discovery.

---

## 3. How It Is Deployed and Wired Together

### Data Flow

```
Operator / AI Assistant
        │
        ▼
  lab-runner tool registry
        │
        ├──► cluster_health.py ──► SSH (ThreadPoolExecutor) ──► All Nodes
        ├──► cluster_temps.py  ──► SSH ──► All Nodes
        ├──► cluster_uptime.py ──► SSH ──► All Nodes
        ├──► check_docker.py   ──► SSH ──► All Nodes
        └──► audit_node.py     ──► SSH ──► Single Node
                │
                ▼
          topology.py (aggregates + renders SVG)
```

### Key Implementation Details

- **SSH execution** is handled by `lab-runner/tools/_exec.py`, which provides `run_ssh` (concurrent SSH command runner) and `spool_text` (output collector). This avoids the overhead of Ansible for quick checks.
- **`check_docker.py` probe command**: Runs `systemctl is-active docker`, then conditionally executes `docker ps` only if Docker is active. This two-stage approach avoids errors on nodes where Docker is intentionally absent.
- **`topology.py` parsing**: Splits raw tool output by sections and colons to build key-value maps. The `render_svg` function reads `inventory.json` to lay out nodes visually.
- **No persistent scheduling**: These tools are pull-based. The operator or AI assistant triggers them when needed—there is no systemd timer or cron job pushing periodic checks.

### Ansible vs. Python Tools — When to Use Which

| Scenario | Tool |
|----------|------|
| Quick manual sweep from terminal | `ansible-playbook cluster-health.yml` |
| Programmatic / AI-driven check | `cluster_health.py` via tool registry |
| Deep-dive on one problematic node | `audit_node.py` |
| Visual topology with live stats | `topology.py` → SVG |
| Docker-specific status | `check_docker.py` |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **SSH** | Secure Shell | The transport protocol used by all Python tools to execute commands remotely on cluster nodes. |
| **SVG** | Scalable Vector Graphics | The output format for `topology.py`'s visual node map—resolution-independent and embeddable in browsers. |
| **IaC** | Infrastructure as Code | The Ansible playbook lives in `homelab-iac/`, treating cluster checks as version-controlled, repeatable code. |
| **KV** | Key-Value | `topology.py` parses tool output into key-value maps (hostname → uptime, hostname → temps) for structured access. |
| **OOM** | Out of Memory | The `free -h` check in the Ansible playbook helps detect memory pressure before OOM kills occur. |
| **TTL** | Time to Live | Uptime values implicitly show how long a node has been running since its last reboot—useful for spotting crash-loops. |
| **ThreadPoolExecutor** | Python concurrent execution primitive | Enables parallel SSH probes across all nodes simultaneously, reducing total check time from N×latency to ~1×latency. |
| **systemd** | Linux init/service manager | `check_docker.py` queries `systemctl is-active` to verify service state; failed units are also flagged by `cluster_health.py`. |
| **Registry** | Tool registry in lab-runner | The central catalog that maps tool names to callable functions, allowing the AI assistant to discover and invoke health checks dynamically. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 07:42 AM EST.*
