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

- **`cluster_health.py`** — Runs a fast, read-only health check across all discovered cluster nodes in `inventory.json`. Role-aware, meaning it adapts checks based on each node's assigned role. Uses `concurrent.futures` to fan out SSH probes in parallel, so a full cluster sweep completes in seconds rather than minutes.

- **`cluster_temps.py`** — Reports CPU and GPU temperature readings from every node. Useful for spotting thermal throttling or a failing fan before it causes an OOM kill or hardware damage.

- **`check_docker.py`** — Verifies that the Docker daemon is running and lists all containers with their status across the cluster. Quick way to confirm services haven't silently crashed.

- **`inspect_docker.py`** — Performs a deeper, single-node Docker inspection over SSH. Accepts a `hostname` (required, resolved from `inventory.json`), an optional `container` name, and a `tail` count (default 50) for recent log lines. Container names are validated against a strict regex (`^[A-Za-z0-9_.-]+$`) to prevent injection. This is the tool you reach for when a specific container is misbehaving and you need its logs.

- **`cluster_uptime.py`** — Collects uptime and 1-minute load average from all nodes. A load average spike with normal uptime often signals a runaway process or I/O bottleneck.

- **`audit_node.py`** — Performs a read-only baseline audit of a single node: disk usage, mount points, memory, and running services. Used to establish a "known good" snapshot or to diff against after a change.

### Discovery & Scaffolding

- **`discover_nodes.py`** — Scans the local LAN to discover new nodes and populate `inventory.json`. Run after adding hardware to the rack.

- **`create_tool.py`** — Scaffolds a new tool file with the correct boilerplate (imports, `TOOL_NAME`, `TOOL_DESC`, SSH helpers) so new operational scripts follow the same pattern.

- **`reset_sandbox.py`** — Resets the sandbox node's overlayroot filesystem back to its immutable base image. Useful after experiments or if the sandbox becomes corrupted.

### Utility

- **`fetch_url.py`** — Fetches a URL and extracts readable plain text from the response. Used by the AI harness to pull documentation or web content into context.

### Ansible Playbook

- **`cluster-health.yml`** — An Ansible playbook in `homelab-iac/playbooks/` that performs uptime, disk, and memory checks across all inventory hosts. Complements the Python tools for cases where you want Ansible-native orchestration or want to run checks from a CI pipeline.

---

## 3. How It's Wired Together

### Shared Infrastructure

All Python tools share a common execution layer via `lab-runner/tools/_exec.py`, which provides:

- **`run_ssh()`** — Establishes an SSH connection to a target node using credentials and hostnames resolved from `inventory.json`.
- **`spool_text()`** — Captures and buffers command output for structured parsing.

### Inventory-Driven Design

`~/lab-runner/inventory.json` is the single source of truth for node hostnames, IP addresses, roles, and SSH details. Every tool reads from this file — no hardcoded IPs. The `discover_nodes.py` tool populates it; all diagnostic tools consume it.

### Capability Gate Integration

The `capability_gate.py` module in `lab-runner/` classifies incoming requests and routes them to the appropriate tool. It uses keyword cues (e.g., `"node"`, `"cluster"`, `"docker"`, `"memory"`, `"oom"`, `"audit"`, `"scan"`) to identify cluster-related intents and matches them against registered tool candidates. This is how the AI harness knows to invoke `cluster_health.py` when you ask "check cluster health" versus routing a coding question to a different path.

### Tool Safety & State Machine

Recent commits show the harness has been hardened with a **4-phase state machine** (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`) and a **2-stage stall abort** mechanism in the watchdog. Tool invocations are gated by `harness_policy.MUTATING_TOOLS` — tools that modify state are flagged and require additional validation before execution. All read-only diagnostic tools (everything listed above) are classified as non-mutating.

### Data Flow

```
User Request → capability_gate.py (intent classification)
  → tool selection from inventory
    → _exec.run_ssh() to target node(s)
      → command output parsed
        → results returned to harness
```

For parallel cluster-wide checks, `concurrent.futures` fans out SSH sessions to all nodes simultaneously, then aggregates results.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **SSH** | Secure Shell | The transport protocol every diagnostic tool uses to reach nodes remotely |
| **LAN** | Local Area Network | The network `discover_nodes.py` scans to find new hardware |
| **JSON** | JavaScript Object Notation | The format of `inventory.json`, the central node registry |
| **OOM** | Out of Memory | A kernel condition where a process is killed for consuming too much RAM; `cluster_temps.py` and `audit_node.py` help diagnose pre-OOM stress |
| **IaC** | Infrastructure as Code | The Ansible playbook (`cluster-health.yml`) lives in `homelab-iac/`, treating cluster checks as version-controlled code |
| **CI** | Continuous Integration | Automated pipelines that could invoke the Ansible playbook or Python tools on schedule |
| **API** | Application Programming Interface | The structured contract between `capability_gate.py` and each tool (TOOL_NAME, TOOL_DESC, args) |
| **Regex** | Regular Expression | Used in `inspect_docker.py` to validate container names and prevent command injection |
| **Daemon** | Background Service | `check_docker.py` verifies the Docker daemon process is alive on each node |
| **Overlayroot** | Writable Overlay on Read-Only Root | The sandbox node uses this filesystem layer; `reset_sandbox.py` wipes it back to base |
| **Load Average** | 1-Min CPU Load | Reported by `cluster_uptime.py`; a value above the CPU core count signals saturation |
| **Mount Point** | Directory Where a Filesystem Is Attached

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 02:33 AM EST.*
