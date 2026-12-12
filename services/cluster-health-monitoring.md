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

Each task registers its output and uses `debug` to display it. The `changed_when: false` flag ensures the playbook is always **read-only**—it never mutates node state.

### Python Tool Suite — `lab-runner/tools/`

These tools are registered in the lab-runner tool registry and invoked programmatically (e.g., by the AI assistant or operator commands). They use **concurrent SSH** via `ThreadPoolExecutor` to fan out probes across all nodes simultaneously, returning structured text output.

- **`cluster_health.py`** — Runs a composite health probe (disk, memory, failed systemd units) across all nodes. Output is parsed into sections by `topology.py` for dashboard rendering.
- **`cluster_temps.py`** — Queries CPU/SSD temperatures across nodes. Used by the topology aggregator to surface thermal health.
- **`check_docker.py`** — Checks whether the Docker daemon is active (`systemctl is-active docker`) and lists running containers via `docker ps`. Uses a shell probe that gracefully handles inactive Docker states.
- **`cluster_uptime.py`** — Collects uptime strings from every node. Output is split by `host: value` pairs in `topology.py` to build the uptime map.
- **`audit_node.py`** — Performs a deep-dive audit on a single named node (e.g., `audit_node(hostname='sandbox')`). Useful for root-causing a specific problem node after a cluster-wide sweep flags it.

### Topology Aggregator — `topology.py`

This module ties the tools together. It:

1. Calls `cluster_health` and `cluster_temps` from the tool registry.
2. Parses their raw text output into structured maps (`health_map`, `temps_map`).
3. Calls `cluster_uptime` and splits each line on `:` to build `uptime_map`.
4. Returns a combined dictionary: `{"health": ..., "temps": ..., "uptime": ...}`.
5. Can render an **SVG dashboard** (`render_svg()`) if `inventory.json` exists, or a fallback notice if it doesn't.

---

## 3. How It Is Deployed and Wired Together

### Deployment Model

- **Ansible playbook** lives in the `homelab-iac` repo under `playbooks/`. It is executed manually: `ansible-playbook playbooks/cluster-health.yml`. No cron or systemd timer is configured.
- **Python tools** live in `lab-runner/tools/` and are auto-discovered by the lab-runner tool registry. Each tool exports a `TOOL_NAME` and `TOOL_DESC` constant. They are invoked via the lab-runner harness (the AI assistant's tool-calling interface) or directly.
- **`inventory.json`** is the single source of truth for node hostnames and IPs. If it's missing, `topology.py` renders a warning SVG instead of crashing.

### Data Flow

```
Operator / AI Assistant
        │
        ▼
  lab-runner tool registry
        │
        ├── cluster_health.py ──► SSH fan-out ──► all nodes
        ├── cluster_temps.py  ──► SSH fan-out ──► all nodes
        ├── cluster_uptime.py ──► SSH fan-out ──► all nodes
        └── check_docker.py   ──► SSH fan-out ──► all nodes
                │
                ▼
          topology.py
        (parse + aggregate)
                │
                ▼
        SVG dashboard / structured dict
```

### Key Implementation Details

- **Concurrent SSH**: All Python tools use `concurrent.futures.ThreadPoolExecutor` to probe nodes in parallel, keeping sweep latency low even with multiple machines.
- **Shared SSH helper**: Tools import `run_ssh` and `spool_text` from `tools/_exec.py`, which handles connection setup and output capture.
- **Docker probe pattern**: `check_docker.py` uses a single shell command that checks `systemctl is-active docker`, then conditionally runs `docker ps` only if the daemon is active—avoiding errors on nodes where Docker isn't installed.
- **No persistent monitoring**: There is no Prometheus, Grafana, or alerting stack. Health checks are **pull-based and on-demand**, not continuous.

### Typical Workflow

1. Operator asks the assistant to check cluster health.
2. Assistant calls `cluster_health()` → gets disk/memory/service status for all nodes.
3. If a node looks suspicious (e.g., `sandbox` at 85% root), assistant calls `audit_node(hostname='sandbox')` for a deep-dive.
4. Assistant may also call `cluster_uptime()` to check for recent reboots or crash-loops.
5. Results are synthesized into a recommendation (e.g., reclaim Docker images, investigate stalled services).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **SSH** | Secure Shell | The transport protocol used by all Python tools to fan out probes to nodes concurrently. |
| **SVG** | Scalable Vector Graphics | The output format for the topology dashboard rendered by `topology.py`. |
| **IaC** | Infrastructure as Code | The Ansible playbook lives in `homelab-iac`, treating infrastructure checks as version-controlled, repeatable code. |
| **KV** | Key-Value | `inventory.json` is a key-value store mapping hostnames to IPs and roles. |
| **OOM** | Out of Memory | The `free -h` check in the Ansible playbook helps detect OOM conditions before they crash services. |
| **TTL** | Time to Live | Not directly used here, but relevant: since there's no TTL or caching layer on health data, every invocation is a fresh live probe. |
| **Fan-out** | — | The pattern of sending the same command to multiple nodes simultaneously via threads. |
| **systemd** | System Daemon | Linux init system; `systemctl is-active` is used to check service states (Docker, etc.). |
| **Pull-based** | — | Health checks are initiated on-demand rather than pushed by a continuous monitoring daemon. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 11:27 AM EST.*
