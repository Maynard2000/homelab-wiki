# Cluster Operations & Monitoring Scripts

## Overview

The homelab maintains a suite of Python-based operational tools and an Ansible playbook for monitoring cluster health, temperature sensors, Docker container status, and uptime across all nodes. These tools live primarily in the `lab-runner/tools/` directory and are orchestrated through a shared node inventory (`~/lab-runner/inventory.json`), enabling fast, parallel diagnostics without manual SSH into each machine.

---

## 1. What Is Installed & Configured

| Component | Location | Purpose |
|-----------|----------|---------|
| `cluster_health.py` | `lab-runner/tools/` | Role-aware health check |
| `cluster_temps.py` | `lab-runner/tools/` | CPU & GPU temperature readings |
| `check_docker.py` | `lab-runner/tools/` | Docker service & containers |
| `inspect_docker.py` | `lab-runner/tools/` | Per-node Docker inspection |
| `cluster_uptime.py` | `lab-runner/tools/` | Uptime & 1-min load average |
| `audit_node.py` | `lab-runner/tools/` | Read-only baseline & disk audit |
| `discover_nodes.py` | `lab-runner/tools/` | LAN scan to populate inventory |
| `create_tool.py` | `lab-runner/tools/` | Scaffold new tools on demand |
| `reset_sandbox.py` | `lab-runner/tools/` | Immutable overlayroot reset |
| `fetch_url.py` | `lab-runner/tools/` | Fetch & extract readable plain text |
| `cluster-health.yml` | `homelab-iac/playbooks/` | Ansible uptime/disk/memory checks |
| `inventory.json` | `~/lab-runner/` | Central node registry |

---

## 2. What Each Tool Does (Plain English)

### Read-Only Diagnostics

- **`cluster_health.py`** — Runs a fast, read-only health check across all discovered cluster nodes in `inventory.json`. Role-aware, meaning it adapts checks based on each node's assigned role. Uses `concurrent.futures` to fan out SSH commands in parallel, so a dozen nodes are checked simultaneously rather than sequentially.

- **`cluster_temps.py`** — Collects CPU and GPU temperature readings from every node. Useful for spotting thermal throttling or a fan that has quietly died before hardware damage occurs.

- **`check_docker.py`** — Verifies that the Docker daemon is running and lists all active containers across the cluster. Gives a quick "is everything up?" answer.

- **`inspect_docker.py`** — Performs a deeper, single-node Docker inspection over SSH. Accepts a `hostname` (required, resolved from `inventory.json`), an optional `container` name, and a `tail` count (default 50) for recent log lines. Validates container names against a strict regex (`^[A-Za-z0-9_.-]+$`) to prevent injection. This is the tool you reach for when one container is misbehaving and you need its logs.

- **`cluster_uptime.py`** — Reports uptime and 1-minute load average for every node. A load average spike with normal uptime often signals a runaway process rather than a reboot loop.

- **`audit_node.py`** — Performs a read-only baseline audit of a single node: disk usage, mount points, and general system state. Safe to run at any time—never mutates the target.

### Discovery & Scaffolding

- **`discover_nodes.py`** — Scans the local LAN to discover new machines and populate `inventory.json` automatically. Eliminates manual IP tracking when you add a node.

- **`create_tool.py`** — Scaffolds a new tool from a template so every tool follows the same structure (tool name, description, argument parsing, SSH execution via `_exec.py`). Keeps the tools directory consistent.

### Utility & Maintenance

- **`reset_sandbox.py`** — Resets the sandbox node's overlayroot filesystem to its immutable base image. Any changes made during experimentation are wiped, returning the node to a known-good state.

- **`fetch_url.py`** — Fetches a URL and extracts readable plain text from the response. Useful for pulling documentation or web content into the lab without a full browser.

### Ansible Playbook

- **`cluster-health.yml`** — An Ansible playbook in `homelab-iac/playbooks/` that performs uptime, disk, and memory checks across all inventory hosts. Complements the Python tools by providing an IaC-driven, idempotent health sweep.

---

## 3. How It Is Wired Together

### Shared Execution Layer

All Python tools import from `lab-runner/tools/_exec.py`, which provides:

- **`run_ssh()`** — Establishes an SSH connection to a target node using credentials and hostnames resolved from `inventory.json`.
- **`spool_text()`** — Captures and buffers command output for structured parsing.

This shared module means every tool uses the same SSH logic, timeout handling, and output capture—no duplicated connection code.

### Inventory as Single Source of Truth

`~/lab-runner/inventory.json` is the central registry. Each node entry contains at minimum a `hostname` field (and typically an IP address and role). Tools like `inspect_docker.py` resolve hostnames against this file:

```python
_INVENTORY_PATH = Path.home() / "lab-runner" / "inventory.json"
```

If a hostname is not found, the tool raises a `ValueError` immediately rather than attempting a blind connection.

### Capability Gate Integration

The `capability_gate.py` module classifies incoming requests and routes them to the appropriate tool. Cluster-related keywords (`node`, `cluster`, `inventory`, `docker`, `memory`, `oom`, `audit`, `scan`, etc.) trigger tool matching. The gate returns a structured response with:

- `intent` — e.g., `REASONING` for pure knowledge questions
- `matched_tools` — which tools are candidates
- `mutating` — whether the action changes state (all diagnostic tools are `False`)
- `missing_capability` — flags if no tool can handle the request

### Parallel Execution Pattern

`cluster_health.py` uses Python's `concurrent.futures` to dispatch SSH checks to all nodes simultaneously. This is critical for cluster-wide sweeps—checking 10+ nodes sequentially would take minutes, but in parallel the total wall time equals the slowest single node.

### Data Flow Summary

1. **Discovery**: `discover_nodes.py` scans LAN → writes entries to `inventory.json`
2. **Query**: A request arrives → `capability_gate.py` classifies intent → selects matching tool(s)
3. **Execution**: Tool reads `inventory.json` → resolves target nodes → calls `run_ssh()` via `_exec.py`
4. **Output**: Results are spooled, parsed, and returned as structured text for display or further processing

### Recent Hardening (from Git history)

Recent commits have added a 2-stage stall abort mechanism to prevent hung SSH sessions, ticket deduplication to avoid duplicate alerts, max-sequence IDs for ordering, and secret redaction to ensure credentials never leak into tool output. The harness itself was refactored into a 4-phase state machine (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`), ensuring every tool invocation follows a safe, auditable lifecycle.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Full Name | Why It Matters Here |
|------|-----------|---------------------|
| **SSH** | Secure Shell | The transport protocol every tool uses to reach remote nodes. All diagnostics flow over SSH. |
| **IaC** | Infrastructure as Code | The Ansible playbook (`cluster-health.yml`) lives in `homelab-iac/`, treating cluster checks as declarative, version-controlled code. |
| **LAN** | Local Area Network | `discover_nodes.py` scans the LAN to find new nodes automatically. |
| **OOM** | Out-of-Memory | Referenced in `capability_gate.py` cluster cues—OOM kills are a key diagnostic trigger for cluster health queries. |
| **JSON** | JavaScript Object Notation | The format of `inventory.json`, the central node registry all tools depend on. |
| **YAML** | Yet Another Markup Language | The format of Ansible playbooks like `cluster-health.yml`.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 06:18 AM EST.*
