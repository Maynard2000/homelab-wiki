# Lab-Runner Tool Catalog

## Overview

The **Lab-Runner** is the AI-assisted orchestration layer for this homelab. It provides a suite of tools that an LLM agent can invoke to inspect, audit, and manage cluster nodes over SSH. The system supports dynamic LLM node routing, mode-aware auto-routing, a 4-zone KV cache architecture, and hardened tool-parsing with retry caps.

Recent development has added an **autonomous root-cause service ticket engine**, a **180-second background hang-watchdog** wired into task heartbeats, and a verified **`reset_sandbox`** tool for immutable overlayroot resets. Smart routing logic sends heavy tasks to `agx-orin` with 65K context while skipping tools on policy questions.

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

- **`audit_node`** — Connects via SSH to a single target node from `inventory.json` and runs a safe, read-only baseline audit: disk usage, memory, kernel version, and key service states. No mutations are made.

- **`check_docker`** — Queries every node in the inventory for Docker service status (active/inactive) and lists all currently running containers. Useful for a quick fleet-wide container overview.

- **`cluster_health`** — A fast, read-only health sweep across all discovered nodes. Checks core metrics (load, memory, disk) and returns a consolidated health report.

- **`cluster_temps`** — Reports CPU and GPU temperatures in Celsius across all nodes. Essential for thermal monitoring in a homelab with mixed hardware.

- **`cluster_uptime`** — Returns uptime duration and 1-minute load average for every node in the inventory.

- **`create_tool`** — Scaffolds a new tool file. Only invoked when the user explicitly asks to create or build a new tool. Recent hardening (commit `4cea7fc`) strips fence/think tokens and retries on syntax errors.

- **`discover_nodes`** — Scans the local LAN for SSH-accessible hosts, detects OS, init system, hardware, RAM, GPU, and Docker status, then updates `inventory.json` and `inventory.md`.

- **`fetch_url`** — Fetches a URL and extracts readable plain text, useful for pulling documentation or status pages into the agent's context.

- **`read_inventory`** — Reads and returns the current cluster inventory state without making any changes.

- **`reset_sandbox`** — Performs an immutable overlayroot reset on a target node. Verified by checking that the boot timestamp changes after reset (commit `3aa41d3`). This tool is now gated behind the mutating-tools confirmation flow (commit `e79e263`).

- **`scan_source_directories`** — Performs a deep file scan of source code repositories with content hashing, enabling change detection and audit trails.

---

## How It's Wired Together

### SSH & Inventory

All tools operate over SSH using credentials defined in `config.py` (`SSH_USER`, `SSH_KEY_PATH`). Node addresses are resolved from `~/lab-runner/inventory.json`. The `discover_nodes` tool populates this inventory automatically.

### Tool Execution Flow

1. The LLM agent selects a tool based on the user's request.
2. The harness parses the tool call (with hardened fence/think stripping and syntax retry).
3. The tool executes over SSH against target node(s).
4. Results are returned to the agent for summarization or further action.

### Safety & Watchdogs

- **Mutating tools** (like `reset_sandbox`) require explicit user confirmation before execution.
- A **180-second hang-watchdog** monitors task heartbeats; if a tool exceeds this window, the task is flagged and the ticket engine is notified.
- The **ticket RCA engine** autonomously investigates service failures, grounded in the cluster profile and registered tool outputs.

### Node Naming

Per commit `da25942`, `pi4-worker-01` has been renamed to **`worker-01`** across telemetry metadata, triage logic, and inventory files.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 03:48 PM EST.*
