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

Each task registers its output and uses the `debug` module to display it. The playbook sets `gather_facts: yes` and `changed_when: false` on all tasks, making it purely read-only and idempotent.

### Python Tools (lab-runner)

These tools are registered in the lab-runner tool registry and invoked programmatically. They read node addresses from `inventory.json` and execute commands over SSH.

- **`cluster_health`** — Runs a fast, read-only health check across all discovered cluster nodes. Covers uptime, disk, memory, temperatures, failed systemd services, and Docker container status in a single sweep.
- **`cluster_temps`** — Reports CPU and GPU temperatures in Celsius across all discovered nodes. Useful for spotting thermal issues on compact hardware like the Orin Nano and AGX Orin.
- **`check_docker`** — Checks the status of the Docker service and lists running containers on all cluster nodes. Recent runs confirmed Docker active on `pihole`, `sandbox`, `ai-master`, `orin-nano`, and `agx-orin`, with errors on `maynard-Z170N-Gaming-5` and `appliance`.
- **`cluster_uptime`** — Reports uptime and 1-minute load average across all nodes. Lightweight and fast for a quick "is everything alive?" check.
- **`audit_node`** — Runs a safe, read-only baseline and disk audit on a single target node from `inventory.json`. More detailed than the cluster-wide sweep—useful for deep-diving one machine.

### Supporting Components

- **`topology.py`** — Aggregates node topology information, providing a structured view of how nodes relate to each other in the cluster.
- **`inventory.json`** — The single source of truth for node addresses, roles, and metadata. Updated by the `discover_nodes` tool when new nodes are found on the LAN.
- **`discover_nodes`** — Scans the local LAN to discover SSH-accessible cluster nodes, detects their OS, init system, hardware, RAM, GPU, and Docker status, then updates `inventory.json` and `inventory.md`.

---

## 3. How It Is Deployed and Wired Together

### Execution Flow

1. **Inventory discovery** (`discover_nodes`) populates `inventory.json` with node IPs, roles, and hardware details.
2. **On-demand invocation** — The operator (or the orchestrator) calls a health tool by name through the lab-runner tool registry. The tool reads `inventory.json`, opens concurrent SSH sessions to each node, runs the relevant commands, and returns structured results.
3. **Ansible path** — For a manual sweep, the operator runs `ansible-playbook cluster-health.yml` from `homelab-iac/`. This uses the Ansible inventory (not `inventory.json`) and targets all hosts defined there.

### Data Flow

```
inventory.json ──► Python tools ──► SSH ──► Node commands
                                          │
                                          ▼
                                   Structured output
                                   (temps, uptime,
                                    docker ps, df, free)
```

The Ansible playbook follows a similar pattern but uses Ansible's own inventory and SSH transport:

```
Ansible inventory ──► cluster-health.yml ──► SSH ──► uptime / df -h / free -h
                                                              │
                                                              ▼
                                                       debug output
```

### Key Design Points

- **No persistent daemon** — All tools are stateless and invoked on demand. There is no systemd timer or cron job automating periodic runs in the current codebase.
- **Read-only by design** — Every tool and playbook task uses `changed_when: false` or equivalent read-only commands. Nothing modifies node state.
- **Concurrent SSH** — The Python tools open parallel SSH connections across nodes, making cluster-wide sweeps fast even with many machines.
- **Error resilience** — Recent commits added defensive tool JSON/Markdown parsing and error recovery in `_wiki_guard`, and capped consecutive tool parse/lint errors at 2 retries in the harness, ensuring a single misbehaving node doesn't block the entire health sweep.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 05:30 AM EST.*
