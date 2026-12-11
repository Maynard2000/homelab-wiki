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

Each task uses `changed_when: false` so the playbook is purely read-only and never reports a false "changed" state. Results are displayed via `debug` messages.

### Python Tool Suite — `lab-runner/tools/`

These tools are registered in the lab-runner tool registry and invoked programmatically (e.g., by the AI assistant or the operator). They use **concurrent SSH** via `ThreadPoolExecutor` for speed.

- **`cluster_health.py`** — Runs a composite health probe across all nodes, returning structured sections (uptime, disk, memory, failed services).
- **`cluster_temps.py`** — Queries CPU/thermal sensors across nodes to surface temperature readings.
- **`cluster_uptime.py`** — Lightweight uptime-only sweep; returns `hostname: uptime_string` pairs.
- **`check_docker.py`** — Checks whether the Docker daemon is active on each node and, if so, lists running containers with ID, name, image, and status. Nodes with `docker: false` in inventory are skipped gracefully.
- **`audit_node.py`** — Performs a deeper single-node audit (services, packages, config drift).

### Topology Aggregator — `topology.py`

`topology.py` is the **glue layer**. It calls `cluster_health`, `cluster_temps`, and `cluster_uptime` from the registry, parses their raw text output into structured maps (`health_map`, `temps_map`, `uptime_map`), and can render an **SVG status diagram** of the cluster. If `inventory.json` is missing, it returns a fallback SVG with a notice prompting node discovery.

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
│  cluster_health ──┐                 │
│  cluster_temps  ──┼──► topology.py  │
│  cluster_uptime ──┘        │        │
│  check_docker              ▼        │
│  audit_node          SVG render     │
└─────────────────────────────────────┘
      │
      ▼ (SSH via _exec.run_ssh)
┌──────────┐ ┌──────────┐ ┌──────────┐
│  Node A  │ │  Node B  │ │  Node C  │
└──────────┘ └──────────┘ └──────────┘
```

### Key Wiring Details

- **SSH execution**: All Python tools use `run_ssh(ip, command, timeout, connect_timeout)` from `lab-runner/tools/_exec.py`. This provides a consistent, tagged SSH call with configurable timeouts (e.g., `check_docker` uses 8s timeout, 3s connect timeout).
- **Inventory-driven**: `inventory.json` is the single source of truth for node hostnames, IPs, and role flags (e.g., `docker: true/false`). Tools skip nodes lacking required fields.
- **Docker probe command**: `check_docker.py` runs a shell one-liner that checks `systemctl is-active docker`, then conditionally runs `docker ps` with a formatted table output.
- **No persistent service**: These tools are **not** deployed as systemd units or cron jobs. They are invoked on demand—either by the operator via CLI or by the AI assistant through the tool registry.

### Ansible Execution

The `cluster-health.yml` playbook is run manually:

```bash
ansible-playbook homelab-iac/playbooks/cluster-health.yml
```

It uses `gather_facts: yes` to collect Ansible facts, then runs the three diagnostic commands against every host in the inventory.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **SSH** | Secure Shell | The transport protocol all Python health tools use to remotely execute commands on cluster nodes. |
| **SVG** | Scalable Vector Graphics | `topology.py` renders cluster status as an SVG diagram—a lightweight, resolution-independent image. |
| **CLI** | Command-Line Interface | The operator invokes tools and playbooks from the command line rather than a GUI. |
| **IaC** | Infrastructure as Code | The Ansible playbook lives in `homelab-iac/`, treating infrastructure configuration as version-controlled code. |
| **systemd** | System Daemon (management suite) | `check_docker.py` uses `systemctl is-active` to verify the Docker daemon's state; systemd is the init/service manager on all Linux nodes. |
| **KV** | Key-Value | `inventory.json` stores node data as key-value pairs (hostname, IP, role flags). |
| **API** | Application Programming Interface | The tool registry acts as an internal API that the AI assistant calls to invoke health checks programmatically. |
| **SVG fallback** | — | When `inventory.json` is absent, `topology.py` gracefully degrades to a notice SVG instead of crashing—important for first-run or misconfigured environments. |
| **`changed_when: false`** | — | An Ansible directive that prevents read-only diagnostic tasks from being reported as "changed," keeping idempotency reporting accurate. |
| **`ThreadPoolExecutor`** | — | Python's standard library for concurrent futures; used by health tools to SSH into multiple nodes in parallel rather than sequentially, dramatically reducing total sweep time. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 12:42 PM EST.*
