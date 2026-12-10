# Lab-Runner Tool Catalog

## Overview

The **Lab-Runner** is the AI-assisted orchestration layer for this homelab. It provides a suite of tools that an LLM agent can invoke to inspect, audit, and manage cluster nodes over SSH. The system has evolved through recent commits to support dynamic LLM node routing, mode-aware auto-routing, a 4-zone KV cache architecture, and hardened tool-parsing with retry caps.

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

---

## What Each Tool Does (Plain English)

- **`audit_node`** — Connects to a single node listed in `inventory.json`, runs safe read-only commands (disk usage, baseline checks), and returns a summary. Useful for spot-checking a machine without making changes.

- **`check_docker`** — Queries every cluster node for Docker service state and lists all running containers. Recent output confirmed Docker active on `pihole` (running `caddy:2-alpine`), `sandbox`, and `ai-master`.

- **`cluster_health`** — A fast, read-only sweep across all discovered nodes. Checks core services and reports pass/fail status. Designed for quick situational awareness.

- **`cluster_temps`** — Reports CPU and GPU temperatures in Celsius across all nodes. Helpful for thermal monitoring in the homelab.

- **`cluster_uptime`** — Reports how long each node has been up and its 1-minute load average. Quick indicator of system stress.

- **`create_tool`** — A gated tool: the agent only invokes this when the user explicitly asks to build a new tool. It scaffolds the tool definition and registers it.

- **`discover_nodes`** — Scans the local LAN for SSH-accessible machines, detects OS, init system, hardware (RAM, GPU), and Docker status, then updates `inventory.json` and `inventory.md`.

- **`fetch_url`** — Retrieves a URL and extracts readable plain-text content, useful for pulling documentation or web resources into the agent's context.

---

## Architecture & Wiring

### Agent Harness & Tool Parsing

The agent loop parses tool calls via `json.loads` on `function.arguments`. Recent commit `44e802c` caps consecutive tool parse/lint errors at **2 retries** before aborting, preventing runaway loops on malformed LLM output.

### 4-Zone KV Cache Architecture

Commit `350d283` introduced a **4-zone KV cache** with thread lifecycle management and a context-aware `create_tool` gate. This means:

- Tool definitions are cached in zones to reduce redundant LLM context loading.
- Thread lifecycle hooks manage cache invalidation between sessions.
- The `create_tool` gate checks context before allowing new tool creation.

### Dynamic LLM Node Routing

Commit `1a069cb` added **dynamic LLM nodes** with **mode-aware Auto routing** and dedicated **Profile/Machines tabs**. The orchestrator can now:

- Route requests to different LLM backends based on mode (Agent, Brainstorm, Raw themes from commit `385dee7`).
- Override node selection per-request.
- Display available machines and metrics in dedicated UI tabs.

### Node Inventory

All cluster tools reference `inventory.json` as the source of truth for node addresses, credentials, and hardware metadata. The `discover_nodes` tool keeps this file current via LAN scanning.

### Wiki Guard

Commits `c1c32d0` and `5c1e1ca` centralized path/markdown linting and error recovery in `_wiki_guard`, enforcing a **max 4-column mobile table** rule across all wiki pages.

---

## Data Flow Summary

1. **User request** → Agent harness parses intent
2. **Tool selection** → Agent picks tool from catalog, constructs JSON arguments
3. **Execution** → Tool runs over SSH against nodes listed in `inventory.json`
4. **Response** → Results returned to agent, formatted for user consumption

The system is designed around **read-only safety** — most tools audit and report rather than modify state, with `create_tool` as the only write-path tool, gated behind explicit user intent.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 11:01 PM EST.*
