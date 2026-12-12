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

- **`cluster_temps.py`** — Queries CPU and GPU temperature sensors across the cluster. Useful for spotting thermal throttling on compact nodes (e.g., Orin modules or small-form-factor boards) before it causes instability.

- **`check_docker.py`** — Verifies that the Docker daemon is running and lists active containers on each node. Gives a quick "is everything up?" answer without logging into each machine.

- **`inspect_docker.py`** — Performs a deeper, targeted Docker inspection on a single named node. Accepts a `hostname` (required, resolved from `inventory.json`), an optional `container` name, and a `tail` parameter (default 50 lines) for recent log output. Validates container names against a strict regex (`^[A-Za-z0-9_.-]+$`) to prevent injection. This is the tool you reach for when `check_docker.py` flags a problem and you need container-level detail.

- **`cluster_uptime.py`** — Collects uptime and 1-minute load average from every node. A quick way to spot rebooted machines or nodes under unexpected CPU pressure.

- **`audit_node.py`** — Performs a read-only baseline audit: disk usage, mount points, memory, and general system state. Useful for drift detection or pre/post-change verification.

### Utility & Automation Tools

- **`discover_nodes.py`** — Scans the local LAN to discover new devices and populate `inventory.json` automatically. Eliminates manual node registration.

- **`create_tool.py`** — Scaffolds a new tool from a template, enforcing the standard structure (tool name, description, argument schema) so every tool integrates cleanly with the lab-runner harness.

- **`reset_sandbox.py`** — Resets the sandbox node's overlayroot filesystem to a known-good state. Critical for recovering from experimental changes on immutable infrastructure.

- **`fetch_url.py`** — Fetches a URL and extracts readable plain text, stripping HTML boilerplate. Used for documentation retrieval and knowledge gathering.

---

## 3. How It Is Deployed & Wired Together

### Shared Infrastructure

All tools share a common execution layer via `lab-runner/tools/_exec.py`, which provides:

- **`run_ssh`** — Establishes SSH connections to target nodes using credentials and hostnames resolved from `inventory.json`.
- **`spool_text`** — Captures and buffers command output for structured parsing.

### Inventory-Driven Architecture

`~/lab-runner/inventory.json` is the single source of truth for node hostnames, IP addresses, roles, and SSH details. Every tool reads from this file rather than hardcoding hosts. The `discover_nodes.py` tool can repopulate it via LAN scanning.

### Capability Gate Integration

The `capability_gate.py` module classifies incoming requests by intent. It uses keyword cues (e.g., "node", "cluster", "docker", "inventory", "oom", "audit") to route requests to the appropriate tool. When a user asks about cluster status, the gate matches against registered tool descriptions and dispatches accordingly.

### Recent Hardening (from Git history)

Recent commits have strengthened the operational toolchain:

- **2-stage stall abort** in watchdog processes prevents hung SSH sessions from blocking the entire cluster check.
- **Ticket deduplication and max-seq IDs** ensure that monitoring alerts don't flood with duplicate tickets.
- **Secret redaction** strips sensitive data from tool output before it's logged or displayed.
- **4-phase state machine** (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`) in the harness ensures tools follow a safe execution lifecycle — planning the action, validating inputs, executing, then updating state.

### Tool Safety Invariant

The most recent commit (`f29edaa`) syncs the tool safety invariant with `harness_policy.MUTATING_TOOLS`, ensuring that tools which modify state are explicitly distinguished from read-only diagnostics. This prevents accidental mutations during routine health checks.

### Data Flow Summary

1. User or automated trigger sends a request.
2. `capability_gate.py` classifies intent and selects the matching tool.
3. Tool reads `inventory.json` to resolve target nodes.
4. `_exec.py` fans out SSH commands (parallel via `concurrent.futures` where applicable).
5. Results are collected, parsed, and returned — with secrets redacted.
6. State updates are logged through the 4-phase harness lifecycle.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **SSH** | Secure Shell | The transport protocol every tool uses to reach nodes remotely. |
| **LAN** | Local Area Network | `discover_nodes.py` scans this to auto-populate the inventory. |
| **JSON** | JavaScript Object Notation | Format of `inventory.json` — the central node registry. |
| **OOM** | Out-of-Memory | Referenced in capability gate cues; OOM kills are a key cluster failure mode these tools help diagnose. |
| **GPU** | Graphics Processing Unit | `cluster_temps.py` monitors GPU thermal sensors alongside CPUs. |
| **CPU** | Central Processing Unit | Primary component monitored for temperature and load average. |
| **IaC** | Infrastructure as Code | The Ansible playbook (`cluster-health.yml`) lives in `homelab-iac/`, treating infrastructure checks as code. |
| **YAML** | Yet Another Markup Language | Format of Ansible playbooks like `cluster-health.yml`. |
| **API** | Application Programming Interface | The tool argument schemas (hostname, container, tail) act as internal APIs. |
| **Regex** | Regular Expression | Used in `inspect_docker.py` to validate container names and prevent injection attacks. |
| **Daemon** | Device And Interrupt Monitor (background process) | `check_docker.py` verifies the Docker daemon is running. |
| **State Machine** | Finite State Machine | The 4-phase harness (`PLAN→VALIDATE→EXECUTE→UPDATE_STATE`) enforces safe tool execution order. |
| **Dedup** | Deduplication | Recent hardening prevents

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 05:05 AM EST.*
