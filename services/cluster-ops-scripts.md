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

- **`cluster_health.py`** — Runs a fast, read-only health check across all discovered cluster nodes in `inventory.json`. Role-aware, meaning it adapts checks based on each node's assigned role. Uses `concurrent.futures` to fan out SSH commands in parallel, so a full-cluster sweep completes in seconds rather than minutes.

- **`cluster_temps.py`** — Collects CPU and GPU temperature readings from every node. Useful for spotting thermal throttling or a failing fan before it causes an OOM kill or hardware damage.

- **`check_docker.py`** — Verifies that the Docker daemon is running on each node and reports which containers are up, exited, or unhealthy. Acts as a quick "are my services alive?" check.

- **`inspect_docker.py`** — Performs a deeper, single-node Docker inspection over SSH. Accepts a `hostname` (required, resolved from `inventory.json`), an optional `container` name, and a `tail` count (default 50) for recent log lines. Validates container names with a strict regex (`^[A-Za-z0-9_.-]+$`) to prevent injection. This is the tool you reach for when `check_docker.py` flags a problem and you need to dig into logs.

- **`cluster_uptime.py`** — Reports uptime and 1-minute load average across all nodes. A load average spike relative to core count is an early warning for runaway processes.

- **`audit_node.py`** — Performs a read-only baseline audit: disk usage, mount points, memory state, and directory classification. Produces a snapshot you can diff against later to detect drift.

### Discovery & Scaffolding

- **`discover_nodes.py`** — Scans the LAN to identify live hosts and populate `inventory.json` automatically. Saves manual IP tracking when you add or replace hardware.

- **`create_tool.py`** — Scaffolds a new tool from a template, wiring in the standard `_exec` helpers (`run_ssh`, `spool_text`) so every new script follows the same conventions.

- **`reset_sandbox.py`** — Resets the sandbox node by leveraging overlayroot, an immutable filesystem layer. Any changes made during testing are wiped on reset, keeping the sandbox clean.

- **`fetch_url.py`** — Fetches a URL and extracts readable plain text, stripping HTML boilerplate. Useful for pulling documentation or status pages into the lab-runner context.

---

## 3. How It Is Deployed & Wired Together

### Shared Execution Layer

All tools import from `lab-runner/tools/_exec.py`, which provides:

- **`run_ssh`** — Wraps SSH connections to cluster nodes, handling authentication and command execution.
- **`spool_text`** — Captures and buffers command output for structured parsing.

### Inventory as Single Source of Truth

`~/lab-runner/inventory.json` is the central registry. Each node entry contains at minimum a `hostname` field (and associated IP). Tools like `inspect_docker.py` resolve hostnames against this file via `_resolve_node()`, which iterates `data["nodes"]` and raises a `ValueError` if the hostname is missing. This means **adding a node to the inventory automatically makes it available to every tool** — no per-tool configuration needed.

### Capability Gate & Intent Routing

The `capability_gate.py` module sits upstream of tool execution. It classifies incoming requests by scanning for cluster-related cues (e.g., `"node"`, `"cluster"`, `"inventory"`, `"docker"`, `"memory"`, `"oom"`, `"ticket"`) versus coding cues. When cluster cues are detected, it surfaces the top candidate tools via `_top_candidates()` so the harness can route the request to the right script. This prevents the LLM from hallucinating commands — it can only invoke tools that are registered and matched.

### Ansible Playbook

`cluster-health.yml` in `homelab-iac/playbooks/` provides an alternative path for uptime, disk, and memory checks using Ansible's native SSH transport. This is useful for scheduled or CI-triggered health sweeps independent of the lab-runner tool suite.

### Recent Hardening (from commits)

- **2-stage stall abort** in the watchdog prevents hung SSH sessions from blocking the entire cluster sweep.
- **Ticket dedup and max-seq IDs** ensure that operational tickets generated from monitoring alerts don't flood the system with duplicates.
- **Secret redaction** strips sensitive values (tokens, passwords) from tool output before it reaches logs or the LLM context.
- **4-phase state machine** (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`) in the harness ensures every tool invocation goes through validation before execution, reducing the risk of accidental mutations.

### Data Flow Summary

1. User or scheduler triggers a tool (via harness or Ansible).
2. `capability_gate.py` classifies intent and selects the tool.
3. Tool reads `inventory.json` to resolve target nodes.
4. `_exec.run_ssh` fans out SSH commands (parallel via `concurrent.futures` where applicable).
5. Output is spooled, parsed, and returned — with secrets redacted.
6. Results feed into monitoring dashboards, ticket generation, or direct user response.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **SSH** | Secure Shell | The transport protocol every tool uses to execute commands on remote nodes. All diagnostics depend on SSH connectivity. |
| **LAN** | Local Area Network | The network `discover_nodes.py` scans to find new cluster nodes automatically. |
| **OOM** | Out of Memory | A kernel condition where a process is killed because the system ran out of RAM. `audit_node.py` and `cluster_health.py` help catch memory pressure before OOM kills occur. |
| **CI** | Continuous Integration | Automated pipelines that can trigger `cluster-health.yml` on a schedule or after changes. |
| **JSON** | JavaScript Object Notation | The format of `inventory.json`, the central node registry all tools depend on. |
| **YAML** | Yet Another Markup Language | The format of Ansible playbooks like `cluster-health.yml`. |
| **API** | Application Programming Interface | The interface through which tools expose their functionality to the harness and capability gate. |
| **DNS** | Domain Name System | Not directly used by these tools, but relevant if nodes are resolved by hostname rather than IP

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 05:36 PM EST.*
