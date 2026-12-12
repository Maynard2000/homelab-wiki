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

- **`cluster_health.py`** — Runs a fast, read-only health check across all discovered cluster nodes in `inventory.json`. Role-aware, meaning it adapts checks based on each node's assigned role. Uses `concurrent.futures` to fan out SSH commands in parallel, then collects results into a single report.

- **`cluster_temps.py`** — Queries CPU and GPU temperature sensors across every node. Useful for spotting thermal throttling or a fan that has quietly died before it causes an OOM kill or hardware damage.

- **`check_docker.py`** — Verifies that the Docker daemon is running on each node and lists all active containers with their status. This is the "is everything up?" check.

- **`inspect_docker.py`** — Performs a deeper, per-node Docker inspection over SSH. Accepts a `hostname` (required, resolved from `inventory.json`), an optional `container` name, and a `tail` count (default 50) for recent log lines. It validates container names against a strict regex (`^[A-Za-z0-9_.-]+$`) to prevent injection. This is the "what's going on inside that container?" tool.

- **`cluster_uptime.py`** — Reports uptime and 1-minute load average for every node. A quick way to spot a node that recently rebooted or is under unexpected CPU pressure.

- **`audit_node.py`** — Performs a read-only baseline audit of a single node: disk usage, mount points, memory, and general system state. Useful after a configuration change to confirm nothing drifted.

### Discovery & Scaffolding

- **`discover_nodes.py`** — Scans the local LAN to discover new nodes and populate `inventory.json` automatically. This is how new machines get added to the cluster registry without manual editing.

- **`create_tool.py`** — Scaffolds a new tool file with the correct boilerplate (imports, `TOOL_NAME`, `TOOL_DESC`, SSH helpers) so new operational scripts follow the same pattern.

### Utility & Maintenance

- **`reset_sandbox.py`** — Resets the sandbox node's overlayroot filesystem back to its immutable base image. Any changes made during experimentation are wiped, restoring a known-good state.

- **`fetch_url.py`** — Fetches a URL and extracts readable plain text from the response, stripping HTML markup. Used by the AI assistant to pull in web content during conversations.

### Ansible Playbook

- **`cluster-health.yml`** — An Ansible playbook in `homelab-iac/playbooks/` that performs uptime, disk, and memory checks across all inventory hosts. Complements the Python tools by providing an alternative orchestration path through Ansible's native SSH and parallelism model.

---

## 3. How It Is Deployed & Wired Together

### Shared Infrastructure

All Python tools share two critical dependencies:

- **`_exec.py`** — A private helper module providing `run_ssh()` and `spool_text()`. Every tool imports from this module, which handles SSH connection setup, command execution, and output capture. This is the single point of SSH wiring for the entire tool suite.

- **`inventory.json`** (`~/lab-runner/inventory.json`) — The central node registry. Each node entry contains at minimum a `hostname` field. Tools like `inspect_docker.py` resolve hostnames against this file to find connection details. `discover_nodes.py` writes new entries here after a LAN scan.

### Capability Gate Integration

The tools are not invoked manually in normal operation. Instead, `capability_gate.py` acts as the routing layer:

- It classifies user intent by scanning for **cluster cues** (keywords like `node`, `cluster`, `inventory`, `docker`, `memory`, `oom`, `status=9`, `ticket`, `audit`, `scan`) and **coding cues**.
- When cluster cues are detected, it surfaces the top candidate tools from a ranked list and routes the request to the appropriate tool.
- It tracks whether a tool is **mutating** (changes state) vs. read-only, enforcing safety boundaries.

### Recent Hardening Changes

Per recent commits, several improvements have landed:

- **2-stage stall abort** in the watchdog system prevents hung SSH sessions from blocking the entire tool suite.
- **Ticket dedup and max-seq IDs** ensure that operational tickets generated from diagnostics don't create duplicates.
- **Secret redaction** strips sensitive data from tool output before it reaches logs or the AI assistant.
- **4-phase state machine** (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`) in the harness ensures tools follow a safe execution lifecycle.

### Data Flow Summary

1. User request arrives → `capability_gate.py` classifies intent
2. Matching tool is selected from `lab-runner/tools/`
3. Tool reads `inventory.json` for target nodes
4. `_exec.py` handles SSH fan-out (parallel via `concurrent.futures` where applicable)
5. Results are collected, sanitized (secret redaction), and returned
6. Output feeds back into the AI assistant or is logged for review

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **SSH** | Secure Shell | The transport protocol every tool uses to reach cluster nodes remotely. |
| **LAN** | Local Area Network | The network `discover_nodes.py` scans to find new cluster members. |
| **OOM** | Out of Memory | A kernel condition where a process is killed for consuming too much RAM. `cluster_health.py` and `audit_node.py` help detect memory pressure before OOM kills occur. |
| **IaC** | Infrastructure as Code | The Ansible playbook (`cluster-health.yml`) lives in `homelab-iac/`, treating cluster checks as version-controlled, repeatable code. |
| **API** | Application Programming Interface | The structured interface through which tools expose their capabilities to the AI assistant via `capability_gate.py`. |
| **JSON** | JavaScript Object Notation | The format of `inventory.json`, the central node registry all tools depend on. |
| **YAML** | Yet Another Markup Language | The format of Ansible playbooks like `cluster-health.yml`. |
| **Regex** | Regular Expression | Used in `inspect_docker.py` to validate container names and prevent command injection. |
| **GPU** | Graphics Processing Unit | `cluster_temps.py` monitors GPU temperatures in addition

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 12:35 PM EST.*
