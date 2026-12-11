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
| `inspect_docker` | Read-only Docker inspection over SSH on a target node |
| `cluster_health` | Fast read-only health check across all nodes |
| `cluster_temps` | CPU & GPU temperatures (°C) across all nodes |
| `cluster_uptime` | Uptime and 1-min load average across all nodes |
| `create_tool` | Scaffold a new tool (only on explicit user request) |
| `discover_nodes` | LAN scan for SSH-accessible nodes; updates inventory |
| `fetch_url` | Fetch and extract readable plain text from a URL |
| `read_inventory` | Read and return the current cluster inventory state |
| `reset_sandbox` | Immutable overlayroot reset with boot-timestamp verification |
| `code_audit_indexer` | Audit a source file across cluster nodes |

---

## Tool Details

### `inspect_docker`

This tool performs read-only Docker inspection over SSH on a specific cluster node. It resolves the target hostname against `~/lab-runner/inventory.json`, validates container names with a strict regex (`^[A-Za-z-z0-9_.-]+$`), and returns structured JSON output.

**Arguments:**
- `hostname` (required) — target node from inventory
- `container` (optional) — omit unless user names a specific container
- `tail` (optional, default 50) — recent log lines if container is specified

### `code_audit_indexer`

Audits a source file across cluster nodes, building an index of code references and dependencies. Useful for understanding how services are wired together across the fleet.

### `reset_sandbox`

Performs an immutable overlayroot reset with boot-timestamp verification. This is a mutating tool — it's governed by the `harness_policy.MUTATING_TOOLS` safety invariant, meaning it requires explicit validation in the VALIDATE phase before execution.

---

## The 4-Phase State Machine

Every tool invocation passes through four phases:

1. **PLAN** — The LLM proposes a tool call with arguments
2. **VALIDATE** — Safety checks run; mutating tools are checked against `harness_policy.MUTATING_TOOLS`; arguments are validated against tool schemas
3. **EXECUTE** — The tool runs (SSH commands, local operations, etc.)
4. **UPDATE_STATE** — Results are logged, inventory may be updated, and the agent receives the output for the next reasoning cycle

This architecture ensures no tool fires without a safety gate, and every action is traceable.

---

## Supporting Infrastructure

### Inventory Resolution

Tools like `inspect_docker` resolve hostnames from `~/lab-runner/inventory.json`. The `_wiki_planner.py` module reads `profile_infra.yaml` from the IaC directory to enumerate nodes, sanitizing hostnames to alphanumeric characters and hyphens for safe use.

### RAG Sync Pipeline

Recent commits show the RAG (Retrieval-Augmented Generation) pipeline now:
- Includes **OtterWiki** in `sync_rag`
- Syncs **Qdrant** vector store on every commit
- Sends deleted document paths during incremental sync
- Keeps `rag_search` inline when verified lessons match

### Watchdog & Ticket Engine

- A **180-second background hang-watchdog** monitors task heartbeats and triggers a 2-stage stall abort
- The **ticket engine** handles root-cause service tickets with deduplication, max-sequence IDs, and secret redaction

---

## Safety Invariants

The `TOOL SAFETY INVARIANT` is synced with `harness_policy.MUTATING_TOOLS`. Any tool that modifies state (like `reset_sandbox` or `create_tool`) must pass through the VALIDATE phase with explicit policy checks. Read-only tools (`audit_node`, `cluster_health`, `inspect_docker`, etc.) can execute more freely but still follow the full state machine cycle.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Meaning | Why It Matters Here |
|------------|---------|---------------------|
| **LLM** | Large Language Model | The AI agent that reasons about and invokes tools |
| **SSH** | Secure Shell | Protocol used to execute commands on remote cluster nodes |
| **RAG** | Retrieval-Augmented Generation | Pipeline that indexes docs into a vector DB so the agent can search them |
| **KV** | Key-Value | The 4-zone KV cache stores context efficiently for the LLM |
| **IaC** | Infrastructure as Code | The `IAC_DIR` contains YAML profiles and docs that define cluster state |
| **LAN** | Local Area Network | `discover_nodes` scans the LAN to find new SSH-accessible machines |
| **JSON** | JavaScript Object Notation | Format for inventory files and tool output |
| **YAML** | YAML Ain't Markup Language | Config format for `profile_infra.yaml` node definitions |
| **API** | Application Programming Interface | Tools expose structured interfaces the LLM can call |
| **CPU** | Central Processing Unit | Monitored by `cluster_temps` and `cluster_uptime` |
| **GPU** | Graphics Processing Unit | Temperature monitoring on `agx-orin` and other GPU nodes |
| **OOM** | Out of Memory | A failure mode the watchdog helps detect via stalled heartbeats |
| **TTL** | Time to Live | Relevant to cache entries and watchdog timeout windows |

**Key Concepts:**

- **Overlayroot** — A read-only root filesystem with a writable overlay layer; `reset_sandbox` discards the overlay to return to a known-good state.
- **State Machine** — A finite sequence of phases (PLAN→VALIDATE→EXECUTE→UPDATE_STATE) that every action must follow, preventing uncontrolled tool execution.
- **Heartbeat** — A periodic signal from a running task; if absent for 180 seconds, the watchdog triggers abort logic.
- **Deduplication** — The ticket engine won't create duplicate tickets for the same root cause, preventing alert fatigue.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 06:56 AM EST.*
