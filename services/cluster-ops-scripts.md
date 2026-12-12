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

- **`cluster_temps.py`** — Queries CPU and GPU temperature sensors across every node. Useful for spotting thermal throttling or a failing fan before it causes an OOM kill or hardware damage.

- **`check_docker.py`** — Verifies that the Docker daemon is running and lists all active containers on each node. Provides a quick "is everything up?" check.

- **`inspect_docker.py`** — Performs a deeper, per-node Docker inspection over SSH. Accepts a `hostname` (required, resolved from `inventory.json`), an optional `container` name, and a `tail` count (default 50) for recent log lines. Validates container names against a strict regex (`^[A-Za-z0-9_.-]+$`) to prevent injection. This is the tool you reach for when a specific container is misbehaving.

- **`cluster_uptime.py`** — Collects uptime and 1-minute load average from every node. A load average spike relative to uptime is an early warning sign of runaway processes.

- **`audit_node.py`** — Performs a read-only baseline audit: disk usage, mount points, and system state. Useful for drift detection and capacity planning.

- **`discover_nodes.py`** — Scans the local LAN to discover new nodes and populate `inventory.json` automatically, so newly added machines appear in monitoring without manual registration.

### Utility & Maintenance Tools

- **`create_tool.py`** — Scaffolds a new tool from a template, enforcing the project's conventions (SSH execution via `_exec.py`, inventory resolution, tool metadata).

- **`reset_sandbox.py`** — Resets the sandbox node's overlayroot filesystem to a known-good state. Critical for recovering from accidental mutations during testing.

- **`fetch_url.py`** — Fetches a URL and extracts readable plain text, stripping HTML/markup. Used for documentation retrieval and web content ingestion.

---

## 3. How It All Wires Together

### Shared Infrastructure

All tools share two foundational modules:

- **`_exec.py`** — Provides `run_ssh()` and `spool_text()` helpers. Every SSH connection goes through this module, ensuring consistent timeout handling, error capture, and output formatting.
- **`inventory.json`** (`~/lab-runner/inventory.json`) — The central node registry. Each node entry contains at minimum a `hostname` and IP address, plus a `role` field that tools like `cluster_health.py` use to tailor their checks.

### Execution Flow

1. **Discovery** — `discover_nodes.py` scans the LAN and writes new nodes into `inventory.json`.
2. **Parallel fan-out** — Cluster-wide tools (`cluster_health.py`, `cluster_temps.py`, `cluster_uptime.py`, `check_docker.py`) read `inventory.json`, then use `concurrent.futures` to SSH into every node simultaneously.
3. **Targeted inspection** — Single-node tools (`inspect_docker.py`, `audit_node.py`) resolve one hostname from inventory and SSH into just that node.
4. **Ansible path** — `cluster-health.yml` in `homelab-iac/playbooks/` provides an alternative Ansible-driven uptime/disk/memory check, useful when you want playbook-based orchestration rather than ad-hoc Python.

### Capability Gate Integration

The `capability_gate.py` module classifies incoming requests by intent. When a user query contains cluster-related cues (e.g., "node", "cluster", "inventory", "docker", "memory", "oom", "ticket"), the gate routes the request toward the appropriate operational tool rather than treating it as a general reasoning task. This ensures monitoring requests are handled by the right script automatically.

### Recent Hardening (from Git history)

Recent commits have improved the operational toolchain:

- **2-stage stall abort** in the watchdog prevents hung SSH sessions from blocking entire cluster sweeps.
- **Ticket dedup and max-seq IDs** ensure that alerts generated by monitoring tools don't create duplicate tickets.
- **Secret redaction** strips sensitive data from tool output before it's logged or displayed.
- **4-phase state machine** (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`) in the harness ensures that any mutating operation (like `reset_sandbox.py`) goes through validation before execution.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **SSH** | Secure Shell | The transport protocol every tool uses to reach cluster nodes remotely. |
| **LAN** | Local Area Network | The network `discover_nodes.py` scans to find new nodes. |
| **OOM** | Out of Memory | A kernel kill event; monitoring load and temps helps prevent OOM conditions. |
| **IaC** | Infrastructure as Code | The Ansible playbook (`cluster-health.yml`) lives in `homelab-iac/`, treating monitoring as declarative code. |
| **API** | Application Programming Interface | The structured interface through which tools expose their functionality to the capability gate and harness. |
| **JSON** | JavaScript Object Notation | The format of `inventory.json`, the central node registry all tools depend on. |
| **YAML** | Yet Another Markup Language | The format of Ansible playbooks like `cluster-health.yml`. |
| **Regex** | Regular Expression | Used in `inspect_docker.py` to validate container names and prevent command injection. |
| **Daemon** | Device And Interrupt Monitor (background process) | Docker runs as a daemon; `check_docker.py` verifies it's alive. |
| **Load Average** | System Load Metric | The 1-minute average of runnable processes; a key early-warning signal in `cluster_uptime.py`. |
| **Overlayroot** | Read-Only Root Filesystem Layer | The sandbox uses this for immutability; `reset_sandbox.py` restores it to a clean state. |
| **State Machine** | Finite State Machine | The 4-phase harness (`PLAN→VALIDATE→EXECUTE→UPDATE_STATE`) ensures safe, auditable operations. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 08:50 AM EST.*
