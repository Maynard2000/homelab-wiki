# Lab Runner Tool Suite

## Overview

The **Lab Runner** is a Python-based automation toolkit deployed at `~/lab-runner/` on the control-plane machine. It provides a collection of modular tools that allow the AI assistant (Raphael) to inspect, monitor, and manage the homelab cluster programmatically. Each tool is a self-contained Python module exposing a standard interface: a `TOOL_NAME` string, a `TOOL_DESC` string, and a `run(**kwargs)` entry point. A central **orchestrator** classifies incoming requests, manages thread lifecycle, and dispatches them to the correct tool via a context-aware `create_tool` gate.

---

## (1) What Is Installed and Configured

The suite lives as a directory tree under `~/lab-runner/`:

| Path | Purpose |
|------|---------|
| `~/lab-runner/` | Root directory for the entire tool suite |
| `~/lab-runner/tools/` | All individual tool modules |
| `~/lab-runner/inventory.json` | Machine-readable cluster inventory |
| `~/lab-runner/inventory.md` | Human-readable Markdown inventory |
| `~/lab-runner/config.py` | Runner configuration (SSH keys, user) |
| `~/lab-runner/history_budget.py` | History/token budget management |
| `~/lab-runner/tools/_wiki_guard.py` | Centralized path/Markdown linting & error recovery |
| `~/lab-runner/tools/_wiki_planner.py` | Wiki page planning & IaC doc discovery |
| `~/lab-runner/tools/code_audit_indexer.py` | Graph-augmented RAG code audit tool |

The orchestrator implements a **4-phase state machine** (refactored in commit `3b90bcc`):

1. **PLAN** — Classify the incoming request and select the appropriate tool.
2. **VALIDATE** — Check arguments, paths, and safety invariants before execution.
3. **EXECUTE** — Run the tool's `run(**kwargs)` entry point.
4. **UPDATE_STATE** — Record results, update context, and return output.

---

## (2) What Each Component Does

### Orchestrator & State Machine

The orchestrator is the brain of the Lab Runner. Every incoming request passes through the four-phase state machine. The **PLAN** phase uses intent classification to pick the right tool. **VALIDATE** enforces safety invariants — notably the `TOOL SAFETY INVARIANT` synced with `harness_policy.MUTATING_TOOLS` (commit `f29edaa`), which ensures mutating tools cannot fire without explicit confirmation. **EXECUTE** runs the selected tool. **UPDATE_STATE** logs the outcome and updates conversation context.

### `_wiki_planner.py`

This module discovers and plans wiki documentation. It:

- Scans the IaC directory (`IAC_DIR / "docs"`) for Markdown runbooks and operational docs.
- Parses `profile_infra.yaml` to enumerate cluster nodes, extracting hostnames and metadata for each node.
- Generates safe slug identifiers from hostnames (alphanumeric + hyphens/underscores only).
- Discovers service subjects via `_service_subjects()` to auto-generate per-service wiki pages.

### `_wiki_guard.py`

Provides centralized Markdown linting, path validation, and error recovery for all wiki-generating tools. It prevents malformed output and ensures consistent formatting.

### `code_audit_indexer.py`

A read-only audit tool that:

- Audits a source file across cluster nodes via SSH (using `SSH_KEY_PATH` and `SSH_USER` from `config.py`).
- Builds a **symbol/import/reference graph** over the surrounding code tree — a graph-augmented RAG index.
- Returns only ranked snippets and call-sites needed to patch the target file.
- Strictly uses only `find`, `grep`, `wc`, `awk`, `sed` remotely — no mutations.
- Leverages `ThreadPoolExecutor` for concurrent multi-node scanning.

### `history_budget.py`

Manages conversation history and token budgets, ensuring the AI assistant stays within context window limits during long sessions.

### `config.py`

Central configuration holding SSH connection details (`SSH_KEY_PATH`, `SSH_USER`) used by all tools that reach out to cluster nodes.

---

## (3) How It Is Deployed and Wired Together

### Deployment Model

The Lab Runner is **not** a systemd service or container — it runs as an in-process Python toolkit invoked by the AI assistant's harness. The harness imports tool modules dynamically via the `create_tool` gate, which maps tool names to their module paths.

### Data Flow

```
User Request
    → Orchestrator (PLAN)
        → Tool Selection via create_tool gate
    → VALIDATE (safety invariants, arg checks)
    → EXECUTE (tool.run(**kwargs))
        → SSH to cluster nodes (config.py credentials)
        → Remote commands (read-only: find/grep/awk/sed)
        → Local file reads (IaC docs, inventory)
    → UPDATE_STATE (log results, update context)
    → Response to User
```

### Key Integrations

- **RAG Sync**: Commits trigger `sync_rag` and Qdrant sync (commit `aafa184`), keeping the vector database current with wiki and documentation changes. Deleted document paths are sent during incremental sync (commit `dfe0085`).
- **Watchdog & Tickets**: A 2-stage stall abort mechanism with ticket deduplication and max-sequence IDs (commit `dac8ccd`) prevents runaway tool executions. Secret redaction ensures credentials never leak into logs or tickets.
- **IaC Directory**: The `_wiki_planner` reads from the infrastructure-as-code repo's `docs/` folder and `profile_infra.yaml` to auto-discover nodes and services.

### Safety Architecture

The `TOOL SAFETY INVARIANT` (synced in commit `f29edaa`) cross-references `harness_policy.MUTATING_TOOLS` to block unauthorized mutations. Tools like `code_audit_indexer` are explicitly read-only by design. The VALIDATE phase acts as a gatekeeper before any EXECUTE phase runs.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **RAG** | Retrieval-Augmented Generation | The Lab Runner syncs wiki/docs into a vector DB (Qdrant) so the AI can retrieve relevant context before answering. |
| **IaC** | Infrastructure as Code | The `_wiki_planner` reads IaC YAML/Markdown to auto-generate documentation from declarative configs. |
| **SSH** | Secure Shell | All remote cluster inspection uses SSH with key-based auth (`SSH_KEY_PATH`). |
| **YAML** | YAML Ain't Markup Language | `profile_infra.yaml` defines cluster node metadata in human-readable format. |
| **API** | Application Programming Interface | Each tool exposes a standard interface (`TOOL_NAME`, `TOOL_DESC`, `run()`) — a mini-API contract. |
| **DB** | Database | Qdrant is the vector database synced on every commit for RAG retrieval. |
| **ID** | Identifier | Ticket dedup uses max-sequence IDs to ensure unique, ordered tracking. |
| **KV** | Key-Value | The inventory and config files are essentially structured key-value stores. |
| **State Machine** | Finite State Machine | The 4-phase orchestrator (PLAN→VALIDATE→EXECUTE→UPDATE_STATE) ensures deterministic, safe tool execution flow. |
| **Token Budget** | Context Window Budget | `history_budget.py` prevents exceeding the AI's context limit by managing conversation history size. |
| **Graph-Augmented RAG** | Symbol/Import/Reference Graph + RAG | `code_audit_indexer` builds a code dependency graph to rank relevant snippets, improving retrieval precision over plain text search. |
| **Stall Abort** | 2-Stage Watchdog Timeout | Prevents hung tool executions from blocking the entire pipeline; escalates from warning to kill. |
| **Secret Redaction** | Credential Masking | Ensures SSH keys, passwords, and tokens never appear in logs, tickets, or AI output. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 10:10 AM EST.*
