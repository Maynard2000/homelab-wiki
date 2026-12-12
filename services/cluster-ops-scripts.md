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

- **`check_docker.py`** — Verifies that the Docker daemon is running and lists container states across the cluster. Catches stopped or crashed containers that should be running.

- **`inspect_docker.py`** — Performs a deeper, single-node Docker inspection over SSH. Accepts a `hostname` argument (resolved from `inventory.json`) and an optional `container` name. When a container is specified, it pulls the last N log lines (default 50) for that container. Validates container names against a strict regex (`^[A-Za-z0-9_.-]+$`) to prevent injection.

- **`cluster_uptime.py`** — Reports uptime and 1-minute load average for all nodes. A high load average relative to core count signals CPU contention.

- **`audit_node.py`** — Performs a read-only baseline audit: disk usage, mount points, and general system state. Useful after adding new hardware or before making configuration changes.

### Utility & Scaffolding Tools

- **`discover_nodes.py`** — Scans the local LAN to discover new machines and populate `inventory.json` automatically, eliminating manual IP bookkeeping.

- **`create_tool.py`** — Scaffolds a new tool script with the standard boilerplate (argument parsing, SSH helpers, inventory resolution) so new operational scripts follow consistent patterns.

- **`reset_sandbox.py`** — Resets the sandbox node by leveraging overlayroot, an immutable-root filesystem mechanism. Changes made during a session are wiped on reset, keeping the sandbox clean.

- **`fetch_url.py`** — Fetches a URL and extracts readable plain text from the response, stripping HTML boilerplate. Used for pulling documentation or web content into the lab-runner context.

---

## 3. How It Is Deployed & Wired Together

### Shared Execution Layer

All tools import from a shared internal module `lab-runner/tools/_exec.py`, which provides:

- **`run_ssh()`** — Opens an SSH connection to a target node and executes a command, returning stdout/stderr. This is the single point of remote execution for every diagnostic tool.
- **`spool_text()`** — Captures and buffers command output for structured parsing.

### Inventory-Driven Architecture

Every tool resolves target nodes through `~/lab-runner/inventory.json`. The file contains a `nodes` array where each entry has at minimum a `hostname` and IP address. Tools like `inspect_docker.py` use a `_resolve_node()` function that iterates the inventory to find the matching entry and extract connection details. This means adding a new node requires only updating the JSON file — no tool code changes.

### Capability Gate Integration

The `capability_gate.py` module classifies incoming requests by intent. It uses keyword cues (e.g., `"node"`, `"cluster"`, `"docker"`, `"memory"`, `"oom"`, `"audit"`, `"scan"`) to route requests toward cluster-aware tool execution rather than general reasoning. This gate sits upstream of the tool dispatch layer and determines which tools are eligible for a given prompt.

### Harness State Machine

Recent refactoring extracted a 4-phase state machine (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`) in the harness layer. When a monitoring tool is invoked:

1. **PLAN** — The system identifies which tool(s) to run based on the request.
2. **VALIDATE** — Arguments are checked (e.g., hostname exists in inventory, container name passes regex).
3. **EXECUTE** — The tool runs via `run_ssh()` over the network.
4. **UPDATE_STATE** — Results are recorded, and any follow-up actions (like ticket creation or watchdog alerts) are triggered.

### Watchdog & Ticket Hardening

Recent commits added a 2-stage stall abort mechanism to the watchdog, ticket deduplication to prevent duplicate alerts, max-sequence IDs for ordering, and secret redaction to ensure sensitive data (tokens, passwords) never appears in ticket bodies or logs.

### RAG Sync Pipeline

The `sync_rag` pipeline now includes OtterWiki content and sends deleted document paths during incremental syncs. Qdrant (the vector database) is synchronized on every commit, ensuring the retrieval-augmented generation index stays current with the latest documentation.

### Ansible Playbook

The `cluster-health.yml` playbook in `homelab-iac/playbooks/` provides an alternative path for health checks using Ansible rather than the Python tools. It performs uptime, disk, and memory checks across the inventory, useful when Ansible is the preferred orchestration layer.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **SSH** | Secure Shell | The transport protocol every diagnostic tool uses to reach remote nodes. All `run_ssh()` calls depend on it. |
| **LAN** | Local Area Network | The network `discover_nodes.py` scans to find new cluster machines automatically. |
| **JSON** | JavaScript Object Notation | The format of `inventory.json`, the central node registry every tool reads from. |
| **RAG** | Retrieval-Augmented Generation | The pipeline that syncs documentation into Qdrant so the AI can answer questions using current lab docs. |
| **OOM** | Out-of-Memory | A kernel condition where a process is killed for consuming too much RAM. The capability gate routes OOM-related queries to cluster tools. |
| **IaC** | Infrastructure as Code | The Ansible playbooks and inventory files that define cluster state declaratively rather than through manual configuration. |
| **CPU** | Central Processing Unit | The component whose temperature and load average are monitored by `cluster_temps.py` and `cluster_uptime.py`. |
| **GPU** | Graphics Processing Unit | Monitored alongside CPU in `cluster_temps.py` for thermal health on nodes with GPUs. |
| **YAML** | Yet Another Markup Language | The format of Ansible playbooks like `cluster-health.yml`. |
| **API**

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 01:15 AM EST.*
