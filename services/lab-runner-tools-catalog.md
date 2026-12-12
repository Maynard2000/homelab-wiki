# Lab-Runner Tool Catalog

## Overview

The **Lab-Runner** is the AI-assisted orchestration layer for this homelab. It provides a suite of tools that an LLM agent can invoke to inspect, audit, and manage cluster nodes over SSH. The system supports dynamic LLM node routing, mode-aware auto-routing, a 4-zone KV-cache architecture, and hardened tool-parsing with retry caps.

Recent development has added an **autonomous root-cause service ticket engine**, a **180-second background hang-watchdog** wired into task heartbeats, and a verified **`reset_sandbox`** tool for immutable overlayroot resets. Smart routing logic sends heavy tasks to `agx-orin` with 65K context while skipping tools on policy questions.

The harness itself runs a **4-phase state machine** — PLAN → VALIDATE → EXECUTE → UPDATE_STATE — ensuring every tool invocation is planned, safety-checked, executed, and logged before the next cycle begins.

---

## Installed Tools

The following tools are registered and available to the agent harness:

| Tool | Purpose |
|------|---------|
| `audit_node` | Read-only baseline & disk audit on a target node |
| `inspect_docker` | Read-only Docker inspection over SSH |
| `cluster_health` | Fast read-only health check across all nodes |
| `cluster_temps` | CPU & GPU temperatures (°C) across all nodes |
| `cluster_uptime` | Uptime and 1-min load average across all nodes |
| `create_tool` | Scaffold a new tool (only on explicit user request) |
| `discover_nodes` | LAN scan for SSH-accessible nodes; updates inventory |
| `fetch_url` | Fetch and extract readable plain text from a URL |
| `read_inventory` | Read and return the current cluster inventory state |
| `reset_sandbox` | Immutable overlayroot reset with boot-timestamp verification |
| `code_audit_indexer` | Audit a source file across cluster nodes, build index |

---

## Tool Details

### `inspect_docker`

Runs read-only Docker inspection over SSH on a target cluster node. It accepts:

- **`hostname`** (required) — target node from `inventory.json`
- **`container`** (optional) — omit unless the user names a specific container
- **`tail`** (optional, default 50) — recent log lines if a container is specified

Internally it resolves the node from `~/lab-runner/inventory.json`, validates container names against a strict regex (`^[A-Za-z0-9_.-]+$`), and executes commands via the shared `_exec.run_ssh` helper.

### `code_audit_indexer`

Audits a source file across cluster nodes and builds an index. This enables cross-node code review and consistency checks without manual SSH sessions.

### `reset_sandbox`

Performs an immutable overlayroot reset with boot-timestamp verification. This is a **mutating** tool — it changes node state — and is governed by the harness's `MUTATING_TOOLS` safety invariant.

---

## Harness Architecture

### 4-Phase State Machine

Every tool invocation passes through four phases:

1. **PLAN** — The LLM proposes a tool call with arguments.
2. **VALIDATE** — The harness checks the proposal against safety policies (e.g., `harness_policy.MUTATING_TOOLS`). Tool names and arguments are parsed with hardened retry caps.
3. **EXECUTE** — The validated tool runs (SSH command, local operation, etc.).
4. **UPDATE_STATE** — Results are logged, inventory may be updated, and the conversation state advances.

### Watchdog & Ticket Engine

- A **180-second background hang-watchdog** monitors task heartbeats. If a task stalls, a 2-stage abort sequence fires.
- The **ticket engine** generates root-cause service tickets with deduplication, max-sequence IDs, and secret redaction to prevent credential leakage in logs.

### RAG Sync Pipeline

Recent commits added:

- **Incremental `sync_rag`** now sends deleted document paths so the vector store stays consistent.
- **OtterWiki** is included in `sync_rag`, and **Qdrant** is synced on every commit.
- **`rag_search`** stays inline when verified lessons match, reducing latency for known-good answers.

### Wiki Planner

The `_wiki_planner.py` module reads `profile_infra.yaml` to enumerate cluster nodes, then generates per-node wiki subjects and runbook pages. It watches the `docs/` directory for operational runbooks and roadmap content.

---

## Safety Invariants

The harness enforces a **Tool Safety Invariant** synced with `harness_policy.MUTATING_TOOLS`. Any tool classified as mutating (like `reset_sandbox`) requires explicit validation before execution. Read-only tools (`audit_node`, `cluster_health`, `inspect_docker`, etc.) can execute without additional gating.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **LLM** | Large Language Model | The AI agent that invokes Lab-Runner tools to manage the homelab |
| **SSH** | Secure Shell | Protocol used by all tools to remotely execute commands on cluster nodes |
| **RAG** | Retrieval-Augmented Generation | Pipeline that keeps the agent's knowledge base (Qdrant vectors) in sync with repo docs |
| **KV-cache** | Key-Value Cache | 4-zone architecture that stores attention state across LLM inference sessions |
| **LAN** | Local Area Network | Network scanned by `discover_nodes` to find SSH-accessible cluster machines |
| **Docker** | — (container platform) | Inspected read-only via `inspect_docker` to audit running services on nodes |
| **API** | Application Programming Interface | How tools expose their capabilities to the LLM agent harness |
| **YAML** | YAML Ain't Markup Language | Config format for `profile_infra.yaml` which defines node inventory |
| **JSON** | JavaScript Object Notation | Format of `inventory.json` used by tools to resolve hostnames to IPs |
| **IaC** | Infrastructure as Code | The `IAC_DIR` referenced by the wiki planner; all cluster config lives in code |
| **TTL** | Time To Live | Relevant to cache zones and watchdog timeouts (180s stall threshold) |
| **OOM** | Out Of Memory | A failure mode the watchdog and health checks help detect before it crashes a node |

**Key Concepts:**

- **State Machine** — A computational model where the system exists in exactly one state at a time and transitions deterministically. The 4-phase harness ensures no tool executes without passing through validation.
- **Overlayroot** — A read-only root filesystem with a writable overlay layer. `reset_sandbox` discards the overlay, returning the node to a known-good state.
- **Heartbeat** — A periodic signal from a running task proving it's alive. The watchdog uses missed heartbeats as stall indicators.
- **Deduplication** — Preventing the ticket engine from creating duplicate tickets for the same root cause, keeping the service log clean.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 09:29 AM EST.*
