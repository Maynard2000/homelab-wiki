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

- **`cluster_health.py`** — Runs a fast, read-only health check across all discovered cluster nodes in `inventory.json`. Role-aware, meaning it adapts checks based on each node's assigned role. Uses `concurrent.futures` to fan out SSH commands in parallel, so a dozen nodes are checked in seconds rather than minutes.

- **`cluster_temps.py`** — Queries CPU and GPU temperature sensors across the cluster. Useful for spotting thermal throttling on compact nodes (e.g., Orin modules or small-form-factor boards) before the kernel triggers an OOM kill or thermal shutdown.

- **`check_docker.py`** — Verifies that the Docker daemon is running and lists all containers with their status (running, exited, restarting). Gives a quick "is everything up?" answer across every node.

- **`inspect_docker.py`** — Performs a deeper, per-node Docker inspection over SSH. Accepts a `hostname` argument (resolved from `inventory.json`), an optional `container` name, and a `tail` count (default 50) for recent log lines. It validates container names against a strict regex (`^[A-Za-z0-9_.-]+$`) to prevent injection. This is the tool you reach for when a specific container is misbehaving and you need its logs.

- **`cluster_uptime.py`** — Reports uptime and 1-minute load average for every node. A load average above the core count signals CPU saturation; a very short uptime after a previous long one hints at an unexpected reboot.

- **`audit_node.py`** — Performs a read-only baseline audit of a single node: disk usage, mount points, memory, and running services. Useful before making changes to confirm the current state.

### Discovery & Scaffolding

- **`discover_nodes.py`** — Scans the local LAN to discover new nodes and populate `inventory.json`. This is how new machines get added to the cluster registry automatically.

- **`create_tool.py`** — Scaffolds a new tool from a template in `lab-runner/tools/`. Ensures every new tool follows the same structure (TOOL_NAME, TOOL_DESC, argument handling) so the harness can discover and invoke it.

### Utility & Maintenance

- **`reset_sandbox.py`** — Resets the sandbox node's overlayroot filesystem back to its immutable baseline. The sandbox is configured with an overlay filesystem so that any writes are ephemeral; this script forces a clean slate.

- **`fetch_url.py`** — Fetches a URL and extracts readable plain text from the response. Used by the AI harness to pull in web content during research or documentation tasks.

### Ansible Playbook

- **`cluster-health.yml`** — An Ansible playbook in `homelab-iac/playbooks/` that runs uptime, disk, and memory checks across all inventory hosts. Complements the Python tools by providing an infrastructure-as-code (IaC) path for health checks that can be triggered from CI or scheduled runs.

---

## 3. How It All Fits Together

### Shared Infrastructure

All Python tools share a common execution layer via `lab-runner/tools/_exec.py`, which provides:

- **`run_ssh()`** — Opens an SSH connection to a target node using credentials and hostnames resolved from `inventory.json`.
- **`spool_text()`** — Captures and buffers command output for structured parsing.

### Inventory-Driven Design

`~/lab-runner/inventory.json` is the single source of truth for node hostnames, IP addresses, and roles. Every tool reads from this file rather than hardcoding addresses. The `capability_gate.py` module uses inventory-aware cues (keywords like `node`, `cluster`, `inventory`, `docker`, `oom`) to route user requests to the correct tool.

### Tool Registration & Discovery

Each tool defines `TOOL_NAME` and `TOOL_DESC` constants. The harness uses these to build a candidate list and match user intent to the right tool. The `create_tool.py` scaffold ensures new tools automatically follow this convention.

### Data Flow

1. User (or AI harness) issues a request like "check Docker on orin."
2. `capability_gate.py` matches cluster-related cues and selects the appropriate tool.
3. The tool reads `inventory.json` to resolve the target hostname to an IP.
4. `run_ssh()` connects to the node and executes the diagnostic command.
5. Output is captured via `spool_text()` and returned as structured text.

### Recent Hardening

Recent commits have strengthened the operational layer:

- **2-stage stall abort** in the watchdog prevents hung SSH sessions from blocking the entire cluster check.
- **Ticket dedup and max-seq IDs** ensure that incident tickets generated from monitoring alerts are not duplicated.
- **Secret redaction** strips sensitive values (tokens, passwords) from tool output before it reaches logs or the AI context window.
- **4-phase state machine** (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`) in the harness ensures tool invocations are validated before execution, reducing the risk of accidental mutations.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **SSH** | Secure Shell | Encrypted remote command execution — the transport layer every diagnostic tool uses to reach cluster nodes. |
| **LAN** | Local Area Network | The private network the cluster lives on; `discover_nodes.py` scans it to find new machines. |
| **IaC** | Infrastructure as Code | The Ansible playbook (`cluster-health.yml`) treats health checks as declarative, version-controlled code rather than ad-hoc commands. |
| **OOM** | Out of Memory | When the Linux kernel kills a process because the system ran out of RAM. Monitoring load and memory helps predict OOM events before they happen. |
| **CI** | Continuous Integration | Automated pipelines that can trigger Ansible playbooks or Python tools on schedule or on commit. |
| **GPU** | Graphics Processing Unit | Temperature-monitored alongside CPU; critical on Orin nodes where thermal throttling can degrade AI inference. |
| **CPU** | Central Processing Unit | The primary compute resource; load average and temperature are tracked per node. |
| **API** | Application Programming Interface | The structured interface through which the AI harness invokes tools via `TOOL_NAME`/`TOOL_DESC` registration. |
| **Regex** | Regular Expression | Pattern-matching syntax used in `inspect_docker.py`

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 10:02 AM EST.*
