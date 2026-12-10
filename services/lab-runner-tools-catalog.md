# Lab-Runner Tool Catalog

## Overview

The **Lab-Runner** is the AI-assisted orchestration layer for this homelab. It provides a suite of tools that an LLM agent can invoke to inspect, audit, and manage cluster nodes over SSH. The system has evolved through recent commits to support dynamic LLM node routing, mode-aware auto-routing, a 4-zone KV cache architecture, and hardened tool-parsing with retry caps.

Recent development has added an **autonomous root-cause service ticket engine** (ticket RCA investigator grounded in cluster profile and registered tools), a **homepage Mailbox tab** for ticket persistence, and smart routing logic that sends heavy tasks to `agx-orin` with 65K context while skipping tools on policy questions.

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
| `scan_source_directories` | Deep file scan of source repos with content hashing |

---

## What Each Tool Does (Plain English)

- **`audit_node`** — Connects to a single node listed in `inventory.json`, runs safe read-only commands (disk usage, baseline checks), and returns a summary. Useful for spot-checking a machine without making changes.

- **`check_docker`** — Queries every cluster node for Docker service state and lists all running containers. Recent output confirmed Docker active on `pihole` (running `caddy:2-alpine`), `sandbox`, and `ai-master`.

- **`cluster_health`** — A fast, read-only sweep across all discovered nodes. Checks core services and reports pass/fail status. Designed for quick situational awareness.

- **`cluster_temps`** — Reports CPU and GPU temperatures in Celsius across all discovered cluster nodes in `inventory.json`.

- **`cluster_uptime`** — Reports uptime and 1-minute load average across all nodes in `inventory.json`.

- **`create_tool`** — ONLY invoked when the user explicitly asks to create, build, or make a new tool. Scaffolds a new tool definition.

- **`discover_nodes`** — Scans the local LAN to discover SSH-accessible cluster nodes. Detects OS, init system, hardware, RAM, GPU, and Docker status, then updates `inventory.json` and `inventory.md`.

- **`fetch_url`** — Fetches a URL and extracts readable plain text content from the response.

- **`read_inventory`** — Reads and returns the current state of the cluster inventory, confirming which nodes are registered and their properties.

- **`scan_source_directories`** — Performs a deep file scan of specified source directories (e.g., `~/lab-runner`, `~/homelab-iac`). Supports configurable max files, depth limits, hidden file inclusion, content scanning, and hash limits. Used for compliance audits and hardware-agnostic directive verification.

---

## Recent Architecture Additions

### Ticket RCA Engine

A new **autonomous root-cause service ticket engine** has been added. It is grounded in the cluster profile and registered tools, meaning it can autonomously investigate service tickets by invoking diagnostic tools and correlating results. Key behaviors:

- Thinking tokens are disabled for JSON ticket RCA to keep output structured
- Prior user intent and tools are inherited on mutation confirmation turns
- Results persist to the homepage **Mailbox tab**

### Smart Routing

Recent commits introduced intelligent task routing:

- **Heavy tasks** (audits, scans, large-context analysis) are routed to `agx-orin` with a 65K context window
- **Policy questions** skip tool invocation entirely
- **Tool output size** is capped for audit/scan tasks to prevent context overflow

### Source Compliance Scanning

The `scan_source_directories` tool enables automated verification against hardware-agnostic directives (DIR-001 through DIR-008). A typical workflow:

1. Scan `~/lab-runner` and `~/homelab-iac` with content scanning enabled
2. Read live inventory with `read_inventory`
3. Cross-reference findings against directive rules
4. Report violations or confirm compliance

---

## Deployment & Wiring

The Lab-Runner operates as an agent harness that orchestrates tool calls against cluster nodes via SSH. Key architectural points:

- **Inventory-driven**: All node-targeting tools read from `inventory.json` as the source of truth
- **LLM routing**: Tasks are dispatched to different model endpoints based on complexity — lighter tasks use local models (e.g., `qwen2.5-coder-14b` on `z170n`), heavy tasks route to `agx-orin`
- **4-zone KV cache**: Supports long-context sessions by partitioning cache across zones
- **Retry caps**: Tool parsing includes hardened retry logic to prevent infinite loops on malformed responses
- **Ticket persistence**: RCA results are stored and surfaced via the homepage Mailbox tab for review

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 12:31 AM EST.*
