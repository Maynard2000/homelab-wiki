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

- **`audit_node`** — Connects via SSH to a single target node from `inventory.json` and runs a safe, read-only baseline and disk audit. Returns system state without making any changes.

- **`check_docker`** — Checks the status of the Docker service and lists running containers on all cluster nodes. Provides a fleet-wide container overview.

- **`cluster_health`** — Runs a fast, read-only health check across all discovered cluster nodes in `inventory.json`. Aggregates key metrics into a single health snapshot.

- **`cluster_temps`** — Reports CPU and GPU temperatures in Celsius across all discovered cluster nodes. Useful for thermal monitoring and identifying hot nodes.

- **`cluster_uptime`** — Reports uptime and 1-minute load average across all nodes in `inventory.json`. Quick way to spot rebooted or overloaded machines.

- **`create_tool`** — ONLY call when the user explicitly asks to create, build, or make a new tool. Scaffolds a new tool definition for the agent harness.

- **`discover_nodes`** — Scans the local LAN to discover SSH-accessible cluster nodes, detects their OS, init system, hardware, RAM, GPU, and Docker status, then updates `inventory.json` and `inventory.md`.

- **`fetch_url`** — Fetches a URL and extracts readable plain text from the response. Useful for pulling documentation or web content into the agent's context.

- **`read_inventory`** — Reads and returns the current cluster inventory state from `inventory.json`. Note: this tool has been trimmed from the default `core_ro` set per recent commit.

- **`reset_sandbox`** — Performs an immutable overlayroot reset with boot-timestamp verification. Restores a node to its known-good state.

- **`scan_source_directories`** — Deep file scan of source repositories with content hashing. Used for code auditing and change detection.

---

## How It's Wired Together

### SSH & Inventory

All tools operate over SSH using credentials defined in `config.py` (`SSH_USER`, `SSH_KEY_PATH`). Node targeting resolves hostnames from `~/lab-runner/inventory.json`, which is populated and maintained by `discover_nodes`.

### Tool Implementation Pattern

Each tool follows a consistent structure (e.g., `inspect_docker.py`):

- Defines `TOOL_NAME` and `TOOL_DESC` constants for agent registration
- Loads inventory via `_load_inventory()` to resolve target nodes
- Enforces output caps (e.g., `_MAX_OUTPUT = 10_000` characters)
- Validates arguments with regex guards (e.g., container name pattern `^[A-Za-z0-9_.-]+$`)

### Recent Changes (from commits)

- **`read_inventory` trimmed** from default `core_ro` tool set — reduces noise in routine operations
- **Dynamic `max_tokens` clamping** for 8K context windows; multi-hop loops gated to spool tools only
- **`n_ctx=active_ctx_limit`** passed to `parse_llama_telemetry` for accurate context tracking
- **KV-cache system prefix preserved**, `rolling_summary` synced, compaction runs async
- **Multi-token fallback** added in `search_output` for compound patterns
- **Retry nudge** on tool argument validation errors to improve agent reliability

### Data Flow

```
User Prompt → LLM Agent → Tool Selection → SSH to Node(s) → Output Parsing → Response
```

The agent harness selects tools based on intent, passes arguments, and receives capped output. The 4-zone KV cache architecture manages context across multi-turn sessions, with heavy tasks routed to `agx-orin` (65K context).

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 10:23 PM EST.*
