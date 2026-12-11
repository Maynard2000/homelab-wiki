# Lab-Runner Tool Catalog

## Overview

The **Lab-Runner** is the AI-assisted orchestration layer for this homelab. It provides a suite of tools that an LLM agent can invoke to inspect, audit, and manage cluster nodes over SSH. The system supports dynamic LLM node routing, mode-aware auto-routing, a 4-zone KV cache architecture, and hardened tool-parsing with retry caps.

Recent development has added an **autonomous root-cause service ticket engine**, a **180-second background hang-watchdog** wired into task heartbeats, and a verified **`reset_sandbox`** tool for immutable overlayroot resets. Smart routing logic sends heavy tasks to `agx-orin` with 65K context while skipping tools on policy questions.

The harness itself runs a **4-phase state machine** — PLAN → VALIDATE → EXECUTE → UPDATE_STATE — ensuring every tool invocation is planned, safety-checked, executed, and logged before the next cycle begins.

---

## Installed Tools

The following tools are registered and available to the agent harness:

| Tool | Purpose |
|------|---------|
| `audit_node` | Read-only baseline & disk audit on a target node |
| `check_docker` | Docker service status + running containers on all nodes |
| `cluster_health` | Fast read-only health check across all nodes |
| `cluster_temps` | CPU & GPU temperatures (°C) across all nodes |
| `cluster_uptime` | Uptime and 1-min load average across all nodes |
| `create_tool` | Scaffold a new tool (only on explicit user request) |
| `discover_nodes` | LAN scan for SSH-accessible nodes; updates inventory |
| `fetch_url` | Fetch and extract readable plain text from a URL |
| `read_inventory` | Read and return the current cluster inventory state |
| `reset_sandbox` | Immutable overlayroot reset with boot-timestamp verification |
| `scan_source_directories` | Deep file scan of source repos with content hashing |

---

## What Each Tool Does (Plain English)

- **`audit_node`** — Connects via SSH to a single target node from `inventory.json` and runs a safe, read-only battery of checks: disk usage, package versions, service states, and kernel info. Returns a structured JSON report.

- **`check_docker`** — Queries Docker service status and lists running containers across all cluster nodes. Provides a fleet-wide container overview without mutating any state.

- **`cluster_health`** — A fast, read-only health sweep across every node. Checks reachability, load, memory pressure, and key service status in a single pass.

- **`cluster_temps`** — Reads CPU and GPU thermal sensors (°C) from all nodes. Useful for spotting thermal throttling or fan failures before they cause outages.

- **`cluster_uptime`** — Reports uptime and 1-minute load average for every node. Quick way to spot a reboot or a spike.

- **`create_tool`** — Scaffolds a new tool file with boilerplate (TOOL_NAME, TOOL_DESC, argument parsing). Only invoked on explicit user request — never autonomously.

- **`discover_nodes`** — Performs a LAN scan for SSH-accessible hosts and updates `inventory.json` with any newly found nodes.

- **`fetch_url`** — Fetches a URL and extracts readable plain text (strips HTML/JS). Used for documentation lookups and web-based diagnostics.

- **`read_inventory`** — Returns the current contents of `inventory.json` — the canonical node registry the agent uses to resolve hostnames to IPs and SSH credentials.

- **`reset_sandbox`** — Performs an immutable overlayroot reset on a target node, then verifies the reset by checking the boot timestamp. Ensures a clean slate after experiments.

- **`scan_source_directories`** — Deep file scan of source repositories with content hashing. Builds an index used by the RAG pipeline for code-aware search.

---

## How It's Wired Together

### Tool Execution Flow

Every tool invocation passes through the **4-phase state machine**:

1. **PLAN** — The LLM selects a tool and arguments based on the user's request.
2. **VALIDATE** — Arguments are checked against the tool's schema and safety policy (`harness_policy.MUTATING_TOOLS` defines which tools can mutate state).
3. **EXECUTE** — The tool runs (SSH commands, local file reads, etc.) with a retry cap and timeout.
4. **UPDATE_STATE** — Results are logged, inventory may be updated, and the next planning cycle begins.

### SSH & Inventory

Tools like `audit_node`, `check_docker`, and `reset_sandbox` resolve target hostnames from `inventory.json` (located at `~/lab-runner/inventory.json`). Each node entry contains the hostname, IP address, and SSH connection details. The `_resolve_node()` helper in each tool module looks up the hostname and raises a `ValueError` if not found.

### Safety Invariants

The `TOOL SAFETY INVARIANT` is synced with `harness_policy.MUTATING_TOOLS` — a whitelist of tools permitted to make changes. Read-only tools (like `cluster_health` and `check_docker`) are always safe to auto-invoke. Mutating tools (like `reset_sandbox`) require explicit user confirmation.

### Watchdog & Ticket Engine

A **180-second background hang-watchdog** monitors task heartbeats. If a task stalls beyond the threshold, a 2-stage abort sequence fires. The **ticket dedup** system prevents duplicate service tickets by using max-sequence IDs and secret redaction to avoid leaking credentials into ticket bodies.

### RAG Sync

The `sync_rag` pipeline runs on every commit, syncing documents to Qdrant (vector DB) and OtterWiki. Deleted document paths are sent during incremental sync to keep the index clean.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **LLM** | Large Language Model | The AI brain that selects and invokes Lab-Runner tools |
| **SSH** | Secure Shell | Protocol used by tools to remotely execute commands on cluster nodes |
| **RAG** | Retrieval-Augmented Generation | Pipeline that indexes docs/code into a vector DB so the LLM can search them |
| **KV-cache** | Key-Value Cache | 4-zone architecture that stores LLM attention state for faster inference |
| **JSON** | JavaScript Object Notation | Format for `inventory.json` and tool output reports |
| **LAN** | Local Area Network | The network `discover_nodes` scans to find new cluster machines |
| **IaC** | Infrastructure as Code | The `IAC_DIR` referenced in the planner for runbook discovery |
| **API** | Application Programming Interface | How tools expose their functions to the agent harness |
| **DB** | Database | Qdrant vector DB used by the RAG sync pipeline |

**Key Concepts:**

- **4-Phase State Machine** — Every tool call goes through PLAN → VALIDATE → EXECUTE → UPDATE_STATE, preventing unvalidated mutations.
- **Overlayroot** — A read-only base filesystem with a writable overlay layer; `reset_sandbox` discards the overlay for a clean state.
- **Heartbeat Watchdog** — A background timer that aborts stalled tasks after 180 seconds to prevent infinite hangs.
- **Ticket Dedup** — Logic that prevents the same root-cause issue from generating duplicate service tickets.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 03:12 AM EST.*
