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

- **`check_docker.py`** — Verifies that the Docker daemon is running on each node and reports which containers are up, exited, or unhealthy.

- **`inspect_docker.py`** — Performs a deeper, single-node Docker inspection over SSH. Accepts a `hostname` argument (resolved from `inventory.json`) and an optional `container` name. When a container is specified, it pulls the last N log lines (default 50) for that container. Validates container names against a strict regex (`^[A-Za-z0-9_.-]+$`) to prevent injection.

- **`cluster_uptime.py`** — Reports uptime and 1-minute load average across all nodes. A quick way to see if a machine has rebooted unexpectedly or is under heavy load.

- **`audit_node.py`** — Performs a read-only baseline audit of a node: disk usage, mount points, and general system state. Useful before making changes to confirm the starting point.

- **`discover_nodes.py`** — Scans the local LAN to discover new machines and populate `inventory.json` automatically, so new nodes don't require manual registration.

### Utility & Mutation Tools

- **`create_tool.py`** — Scaffolds a new tool file with the correct boilerplate (imports, `TOOL_NAME`, `TOOL_DESC`, argument parsing) so new operational scripts follow the same pattern.

- **`reset_sandbox.py`** — Resets a node running overlayroot (an immutable root filesystem) back to its base state. This is the "undo button" for sandbox experiments.

- **`fetch_url.py`** — Fetches a URL and extracts readable plain text from the response, stripping HTML boilerplate. Used for pulling documentation or web content into the lab.

---

## 3. How It Is Deployed & Wired Together

### Shared Infrastructure

All tools share two critical dependencies:

- **`_exec.py`** — A private helper module inside `lab-runner/tools/` that provides `run_ssh()` (opens an SSH connection to a remote node and executes a command) and `spool_text()` (collects and returns command output). Every diagnostic tool imports from this module, keeping SSH logic DRY.

- **`inventory.json`** — The central node registry at `~/lab-runner/inventory.json`. Each entry contains at minimum a `hostname` and IP address. Tools like `cluster_health.py` and `inspect_docker.py` resolve hostnames from this file to determine where to SSH.

### Capability Gate & Intent Routing

The `capability_gate.py` module sits upstream of the tools. It classifies incoming requests by intent:

- **Cluster cues** (e.g., "node", "cluster", "inventory", "docker", "memory", "oom", "ticket") route the request toward operational tools.
- **Coding cues** without cluster context route to reasoning-only mode (no tool execution).
- The gate uses `_top_candidates()` to rank the top 8 matching tools based on the prompt, providing the LLM with a shortlist of relevant tools before execution.

This prevents the system from accidentally running cluster diagnostics when the user is asking a general knowledge question.

### Ansible Playbook

The `cluster-health.yml` playbook in `homelab-iac/playbooks/` provides an alternative, Ansible-driven path for uptime, disk, and memory checks. While the Python tools offer fast ad-hoc diagnostics, the playbook integrates with the broader IaC (Infrastructure as Code) workflow and can be triggered via CI/CD or scheduled runs.

### Recent Hardening Changes

Recent commits have tightened the operational layer:

- **2-stage stall abort** in the watchdog prevents hung SSH sessions from blocking the entire cluster check.
- **Ticket dedup and max-seq IDs** ensure that incident tickets generated from monitoring alerts are not duplicated and use sequential identifiers.
- **Secret redaction** strips sensitive data (tokens, passwords) from tool output before it is logged or displayed.
- **4-phase state machine** (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`) in the harness ensures every tool invocation goes through validation before execution, reducing the risk of accidental mutations.

### Data Flow Summary

1. User request arrives → `capability_gate.py` classifies intent and selects candidate tools.
2. Selected tool (e.g., `cluster_health.py`) reads `inventory.json` for target nodes.
3. Tool calls `_exec.run_ssh()` to execute read-only commands on each node in parallel.
4. Results are collected via `spool_text()`, formatted, and returned to the user.
5. If anomalies are detected, the watchdog/ticket system may generate a deduplicated incident ticket with secrets redacted.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **IaC** | Infrastructure as Code | The Ansible playbooks and inventory files are version-controlled, making cluster config reproducible and auditable. |
| **SSH** | Secure Shell | The protocol every diagnostic tool uses to remotely execute commands on cluster nodes. |
| **LAN** | Local Area Network | `discover_nodes.py` scans the LAN to find new machines automatically. |
| **OOM** | Out of Memory | Listed as a cluster cue in `capability_gate.py`; OOM kills are a common failure mode the monitoring tools help detect. |
| **DRY** | Don't Repeat Yourself | The `_exec.py` shared module prevents duplicating SSH logic across every tool. |
| **CI/CD** | Continuous Integration / Continuous Deployment | The Ansible playbook can be triggered automatically in a CI/CD pipeline for scheduled health checks. |
| **GPU** | Graphics Processing Unit | `cluster_temps.py` monitors GPU temperatures in addition to CPU, critical for AI/accelerated workloads. |
| **Regex** | Regular Expression | `inspect_docker.py` uses a regex to validate container names and prevent command injection via malicious input. |
| **State Machine

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 01:50 PM EST.*
