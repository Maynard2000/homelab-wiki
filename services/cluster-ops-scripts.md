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

- **`cluster_temps.py`** — Queries CPU and GPU temperature sensors across the cluster. Useful for spotting thermal throttling on compact nodes (e.g., Orin modules) before the kernel triggers an OOM kill or thermal shutdown.

- **`check_docker.py`** — Verifies that the Docker daemon is running and lists active containers on each node. Acts as a quick "is anything down?" check.

- **`inspect_docker.py`** — Performs a deeper, single-node Docker inspection over SSH. Accepts a `hostname` argument (required, resolved from `inventory.json`), an optional `container` name, and a `tail` count (default 50) for recent log lines. Validates container names against a strict regex (`^[A-Za-z0-9_.-]+$`) to prevent injection. This is the tool you reach for when `check_docker.py` flags a problem and you need container-level detail.

- **`cluster_uptime.py`** — Reports uptime and 1-minute load average for every node. A load average spike relative to core count is often the earliest signal of a runaway process or memory pressure.

- **`audit_node.py`** — Performs a read-only baseline audit: disk usage, mount points, and general system state. Designed to be safe to run at any time without side effects.

### Discovery & Scaffolding

- **`discover_nodes.py`** — Scans the local LAN to discover new nodes and populate `inventory.json` automatically. Eliminates manual registry updates when hardware is added.

- **`create_tool.py`** — Scaffolds a new tool file with the correct boilerplate (imports, `TOOL_NAME`, `TOOL_DESC`, SSH helpers) so new operational scripts follow the same conventions.

### Maintenance & Utilities

- **`reset_sandbox.py`** — Resets the sandbox node's overlayroot filesystem back to its immutable base image. Useful after experiments or if the sandbox enters an inconsistent state.

- **`fetch_url.py`** — Fetches a URL and extracts readable plain text from the response. Used by the AI harness to pull documentation or web content into context.

### Ansible Playbook

- **`cluster-health.yml`** — An Ansible playbook in `homelab-iac/playbooks/` that performs uptime, disk, and memory checks across inventory hosts. Complements the Python tools when you want results in Ansible's output format or need to integrate with existing Ansible workflows.

---

## 3. How It Is Deployed & Wired Together

### Shared Infrastructure

All Python tools share two internal modules:

- **`_exec.py`** — Provides `run_ssh()` (executes a command on a remote node over SSH) and `spool_text()` (captures and buffers output). This is the single SSH abstraction layer; no tool opens its own SSH connection.
- **`inventory.json`** (`~/lab-runner/inventory.json`) — The central node registry. Each node entry includes `hostname` and IP. Tools resolve hostnames against this file rather than hardcoding addresses.

### Capability Gate Integration

The `capability_gate.py` module classifies incoming user intents. When cluster-related cues are detected (keywords like `node`, `cluster`, `inventory`, `docker`, `memory`, `oom`, `status=9`, `ticket`), the gate routes the request to the appropriate tool. This means the AI harness can autonomously invoke `cluster_health.py`, `inspect_docker.py`, or other tools based on natural language queries like "check node status" or "why did the container restart?"

### Recent Hardening (from Git history)

Recent commits have strengthened the operational layer:

- **2-stage stall abort** in the watchdog prevents hung SSH sessions from blocking the entire cluster check.
- **Ticket dedup and max-seq IDs** ensure that when a health check detects a problem, duplicate tickets aren't created and ticket IDs are monotonically increasing.
- **Secret redaction** strips sensitive data from tool output before it reaches logs or the AI context window.
- **4-phase state machine** (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`) in the harness ensures mutating operations are validated before execution.

### Data Flow

1. User (or AI harness) triggers a tool via natural language or direct invocation.
2. `capability_gate.py` classifies intent and selects the tool.
3. Tool reads `inventory.json` to resolve target nodes.
4. `_exec.run_ssh()` fans out SSH commands (parallel via `concurrent.futures` where applicable).
5. Results are collected, redacted, and returned as structured output.
6. If anomalies are detected, the watchdog/ticket system may file a deduplicated ticket.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **SSH** | Secure Shell | The transport layer every tool uses to reach remote nodes. All diagnostics are remote-executed over SSH. |
| **LAN** | Local Area Network | `discover_nodes.py` scans the LAN to find new nodes automatically. |
| **OOM** | Out of Memory | The kernel's OOM killer terminates processes under memory pressure. `cluster_uptime.py` load spikes and `cluster_temps.py` readings help predict OOM events before they happen. |
| **IaC** | Infrastructure as Code | The Ansible playbook (`cluster-health.yml`) lives in `homelab-iac/`, treating infrastructure checks as version-controlled, repeatable code. |
| **API** | Application Programming Interface | The structured interface between tools and the AI harness via `capability_gate.py`. |
| **JSON** | JavaScript Object Notation | The format of `inventory.json` and tool output — human-readable, machine-parseable. |
| **YAML** | Yet Another Markup Language | The format of Ansible playbooks like `cluster-health.yml`. |
| **GPU** | Graphics Processing Unit | `cluster_temps.py` monitors GPU temperatures, critical for AI inference nodes. |
| **CPU** | Central Processing Unit | Temperature and load monitoring target across all nodes. |
| **Regex** | Regular Expression | `inspect_docker

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 09:29 PM EST.*
