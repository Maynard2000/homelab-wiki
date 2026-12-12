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

Each task registers its output and uses `debug` to display it. The `changed_when: false` directive ensures the playbook is always idempotent—it never reports a change, since it only reads state.

### Python Tool Suite (lab-runner)

These tools are registered in the lab-runner tool registry and invoked programmatically (e.g., by the AI assistant or operator commands). They use **concurrent SSH** via `ThreadPoolExecutor` to probe all nodes in parallel, making them significantly faster than sequential checks.

- **`cluster_health.py`** — Runs a composite health probe across all nodes. Returns structured sections (disk, memory, services) that `topology.py` can parse into a unified health map.
- **`cluster_temps.py`** — Queries temperature sensors on each node. Output is parsed by `topology.py` into a `temps_map` for thermal monitoring.
- **`cluster_uptime.py`** — Collects uptime strings from every node. `topology.py` splits each line on `:` to build a `host → uptime` mapping.
- **`check_docker.py`** — Checks whether the Docker daemon is active (`systemctl is-active docker`) and, if so, lists running containers via `docker ps`. Uses `run_ssh` and `spool_text` from the internal `_exec` module for concurrent execution.
- **`audit_node.py`** — Performs a deep-dive audit on a single named node (e.g., `audit_node(hostname='sandbox')`). Useful for investigating a specific problem host after a cluster-wide sweep flags it.

### Topology Aggregator — `topology.py`

This module ties the tools together. It calls `cluster_health`, `cluster_temps`, and `cluster_uptime` from the registry, parses their raw output into structured dictionaries (`health_map`, `temps_map`, `uptime_map`), and can render an **SVG topology view** of the cluster. If `inventory.json` is missing, it returns a placeholder SVG prompting node discovery.

---

## 3. How It Is Deployed and Wired Together

### Deployment Model

- **Ansible playbook**: Lives in `homelab-iac/playbooks/cluster-health.yml`. Executed manually with `ansible-playbook cluster-health.yml`. Uses the standard Ansible inventory to target all hosts.
- **Python tools**: Each tool file lives in `lab-runner/tools/` and registers itself via a `TOOL_NAME` constant. The lab-runner harness discovers and loads them into its tool registry at startup. No systemd units or cron jobs are involved.
- **Inventory**: `~/lab-runner/inventory.json` holds the node list. This is the single source of truth for which hosts the Python tools will probe.

### Data Flow

1. **Operator or AI assistant** invokes a tool (e.g., `cluster_health()`) through the lab-runner interface.
2. The tool opens **concurrent SSH sessions** to every node listed in `inventory.json` using `ThreadPoolExecutor`.
3. Each node runs the probe command (e.g., `df -h`, `systemctl is-active docker`).
4. Results are spooled back and returned as structured text.
5. `topology.py` can aggregate results from multiple tools into a combined view and render an SVG dashboard.

### Key Ports & Protocols

- **SSH (port 22)** — All Python tools rely on SSH connectivity to each node. The `_exec` module handles connection management.
- **No additional ports** are opened by these tools themselves; they are purely read-only probes.

### Typical Workflow

```
Operator: "Check cluster health"
  → lab-runner invokes cluster_health()
    → SSH to all nodes in inventory.json
    → Returns disk/memory/service status
  → Operator sees sandbox at 85% disk
  → Invokes audit_node(hostname='sandbox')
    → Deep-dive: /var at 3.0G, Docker images reclaimable
  → Remediation decision made
```

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **SSH** | Secure Shell | The transport protocol all Python health tools use to reach nodes. Without SSH access, no remote probing is possible. |
| **SVG** | Scalable Vector Graphics | The format `topology.py` renders for the visual cluster dashboard. Lightweight and resolution-independent. |
| **YAML** | Yet Another Markup Language | The format of Ansible playbooks like `cluster-health.yml`. Human-readable config that defines tasks. |
| **API** | Application Programming Interface | The tool registry in lab-runner exposes each health tool as a callable API the assistant or operator can invoke. |
| **ID** | Identifier | Used in `audit_node(hostname='sandbox')` — each node has a unique identifier for targeted investigation. |
| **IaC** | Infrastructure as Code | The Ansible playbook lives in `homelab-iac/`, treating infrastructure checks as version-controlled, repeatable code. |
| **KV** | Key-Value | `topology.py` builds KV maps (`host → uptime`, `host → temps`) from raw tool output for structured access. |
| **RAM** | Random Access Memory | The `free -h` check monitors RAM usage to detect memory pressure before it causes OOM kills. |
| **OOM** | Out of Memory | The kernel's OOM killer terminates processes when RAM is exhausted. Monitoring memory prevents surprise OOM events. |
| **CPU** | Central Processing Unit | Temperature sensors (`cluster_temps.py`) monitor CPU thermal state to prevent throttling or hardware damage. |
| **JSON** | JavaScript Object Notation | The format of `inventory.json`, the node list that drives all Python tool execution. |
| **TLS** | Transport Layer Security | SSH sessions are encrypted via TLS-like protocols, ensuring health data isn't intercepted in transit. |
| **CI/CD** | Continuous Integration / Continuous Deployment | While these tools aren't wired into a CI/CD pipeline yet, they could be triggered by pipeline events for automated health gates. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 03:13 PM EST.*
