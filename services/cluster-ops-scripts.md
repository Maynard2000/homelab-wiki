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

- **`cluster_temps.py`** — Queries CPU and GPU temperature sensors across every node. Useful for spotting thermal throttling or a fan failure before it causes an OOM kill or hardware damage.

- **`check_docker.py`** — Verifies that the Docker daemon is running and lists all containers and their status on each node. Catches stopped or crashed containers early.

- **`inspect_docker.py`** — Performs a deeper, single-node Docker inspection over SSH. Accepts a `hostname` argument (resolved from `inventory.json`) and an optional `container` name. When a container is specified, it pulls the last N log lines (default 50) for that container. Validates container names against a strict regex (`^[A-Za-z0-9_.-]+$`) to prevent injection.

- **`cluster_uptime.py`** — Collects uptime and 1-minute load average from every node. A quick way to spot a node that recently rebooted or is under heavy load.

- **`audit_node.py`** — Performs a read-only baseline audit of a single node: disk usage, mount points, memory, and running services. Useful when onboarding a new node or investigating a disk-space alert.

### Discovery & Scaffolding

- **`discover_nodes.py`** — Scans the local LAN to discover new devices and populate `inventory.json` automatically. Eliminates manual IP bookkeeping.

- **`create_tool.py`** — Scaffolds a new tool file with the correct boilerplate (imports, `TOOL_NAME`, `TOOL_DESC`, argument parsing) so new operational scripts follow the same pattern.

- **`reset_sandbox.py`** — Resets the sandbox node's overlayroot filesystem back to its immutable base image. Any changes made during experimentation are wiped on the next boot.

- **`fetch_url.py`** — Fetches a URL and extracts readable plain text from the response. Used by the AI assistant to pull documentation or web content during conversations.

### Ansible Playbook

- **`cluster-health.yml`** — An Ansible playbook in `homelab-iac/playbooks/` that performs uptime, disk, and memory checks across the inventory. Complements the Python tools when you want to run checks through the standard Ansible workflow.

---

## 3. How It Is Wired Together

### Shared Infrastructure

All Python tools share a common execution layer:

- **`_exec.py`** — Internal module providing `run_ssh()` and `spool_text()` helpers. Every tool imports from this module, which handles SSH connection setup, command execution, and output capture. This is the single point of contact between the tools and remote nodes.

- **`inventory.json`** (`~/lab-runner/inventory.json`) — The central node registry. Each entry contains at minimum a `hostname` and IP address. Tools like `cluster_health.py` and `inspect_docker.py` resolve hostnames from this file to get connection details.

### Capability Gate Integration

The `capability_gate.py` module classifies incoming user intents. When a message contains cluster-related cues (e.g., "node", "cluster", "docker", "memory", "oom", "ticket"), the gate routes the request toward the appropriate tool. This is how the AI assistant knows to invoke `cluster_health.py` or `inspect_docker.py` when you ask about node status.

### Recent Hardening & Refactors

Recent commits have strengthened the operational layer:

- **2-stage stall abort & ticket dedup** — The watchdog and ticket system now use a two-stage abort process and deduplicate tickets using max-sequence IDs. Secret redaction ensures sensitive data is stripped from logs and tickets.
- **4-phase state machine** — The harness was refactored into a PLAN → VALIDATE → EXECUTE → UPDATE_STATE pipeline, making tool execution more predictable and auditable.
- **RAG sync updates** — `sync_rag` now includes OtterWiki and sends deleted document paths during incremental syncs, keeping the knowledge base current.

### Data Flow Summary

1. User asks a question → `capability_gate.py` classifies intent
2. Intent matches a tool → tool is invoked with arguments
3. Tool reads `inventory.json` for node details
4. `_exec.py` opens SSH connections to target nodes
5. Commands run on nodes, output is captured and returned
6. Results are formatted and sent back to the user

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **SSH** | Secure Shell | The protocol every tool uses to connect to remote nodes and run commands. |
| **LAN** | Local Area Network | The network `discover_nodes.py` scans to find new devices. |
| **OOM** | Out of Memory | A condition where the kernel kills processes due to memory exhaustion; `cluster_health.py` and `audit_node.py` help catch this early. |
| **RAG** | Retrieval-Augmented Generation | The system that keeps the AI's knowledge base synced with the latest docs; recent commits improved its sync logic. |
| **IaC** | Infrastructure as Code | The Ansible playbooks and inventory files that define the cluster declaratively. |
| **YAML** | Yet Another Markup Language | The format used for Ansible playbooks like `cluster-health.yml`. |
| **JSON** | JavaScript Object Notation | The format of `inventory.json`, the central node registry. |
| **API** | Application Programming Interface | The structured interface through which tools expose their capabilities to the AI assistant. |
| **Regex** | Regular Expression | Used in `inspect_docker.py` to validate container names and prevent command injection. |
| **Daemon** | Background Process | Docker runs as a daemon; `check_docker.py` verifies it's alive on each node. |
| **Overlayroot** | Immutable Root Filesystem | A read-only base filesystem; `reset_sandbox.py` restores it to its clean state. |
| **GPU** | Graphics Processing Unit | Temperature sensor target for `cluster_temps.py` on GPU-equipped nodes. |
| **CPU** | Central Processing Unit | The

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 04:21 PM EST.*
