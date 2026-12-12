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

---

## (2) What Each Component Does

### Orchestrator — 4-Phase State Machine

Refactored in commit `3b90bcc`, the orchestrator runs every request through four deterministic phases:

1. **PLAN** — Classify the incoming request and select the appropriate tool.
2. **VALIDATE** — Check arguments, paths, and safety invariants before execution. This phase enforces the **TOOL SAFETY INVARIANT**, which was synced with `harness_policy.MUTATING_TOOLS` in commit `f29edaa`. Any tool flagged as mutating must pass additional guard checks before proceeding.
3. **EXECUTE** — Run the selected tool's `run(**kwargs)` entry point in a managed thread.
4. **UPDATE_STATE** — Record results, update internal state, and prepare the response.

This state machine ensures no tool executes without passing validation, and that mutating operations are explicitly gated.

### Tool Safety Invariant & Watchdog

Commit `dac8ccd` introduced several hardening measures:

- **2-Stage Stall Abort** — The watchdog monitors tool execution and can abort stalled operations in two stages: a soft warning followed by a hard kill, preventing runaway processes from consuming cluster resources.
- **Ticket Dedup** — Duplicate tickets are suppressed to avoid redundant alerts or actions.
- **Max-Seq IDs** — Ticket identifiers use a maximum sequence number scheme to prevent ID collisions.
- **Secret Redaction** — Sensitive data (SSH keys, tokens, passwords) is automatically redacted from tool output before it reaches the AI or logs.

### `code_audit_indexer.py`

This tool audits a source file across cluster nodes. It:

- Builds a **symbol/import/reference graph** over the surrounding source tree (graph-augmented RAG index).
- Returns only the **ranked snippets and call-sites** needed to patch the target file.
- Is **strictly read-only**: only `find`, `grep`, `wc`, `awk`, and `sed` are executed remotely via SSH.
- Uses `ThreadPoolExecutor` for concurrent remote execution across nodes.
- Reads SSH credentials from `config.py` (`SSH_KEY_PATH`, `SSH_USER`).

### `_wiki_planner.py`

The wiki planner discovers and organizes documentation for wiki page generation:

- Scans the **IaC directory** (`IAC_DIR`) for Markdown docs under `docs/` and organizes them into runbook subjects.
- Reads `profile_infra.yaml` to enumerate cluster nodes, sanitizing hostnames for safe use as slugs.
- Discovers service subjects via `_service_subjects()` for automated service documentation.
- References `history_budget.py` and other runner modules for context-aware page planning.

### `_wiki_guard.py`

Provides centralized path validation, Markdown linting, and error recovery for all wiki-related operations. Acts as a safety layer preventing malformed paths or broken Markdown from propagating.

### `history_budget.py`

Manages the token budget for conversation history, ensuring the AI's context window is used efficiently by trimming or summarizing older interactions.

### RAG Sync Pipeline

Recent commits (`dfe0085`, `aafa184`, `c3af6f0`) refined the RAG synchronization:

- **`sync_rag`** now sends deleted document paths during incremental sync, ensuring stale entries are purged from the vector store.
- **OtterWiki** is included in `sync_rag`, and **Qdrant** is synced on every commit to keep the vector database current.
- **`rag_search`** is kept inline when verified lessons match, avoiding unnecessary external lookups.

---

## (3) How It Is Deployed and Wired Together

### Deployment Model

The Lab Runner is **not** a systemd service or container. It runs as a Python toolkit invoked by the AI assistant's harness. The directory `~/lab-runner/` is managed as part of the homelab's configuration management.

### Data Flow

```
AI Request → Orchestrator (PLAN)
  → Tool Selection → VALIDATE (safety invariant check)
    → EXECUTE (tool.run(**kwargs) in thread)
      → Remote SSH to cluster nodes (if needed)
    → UPDATE_STATE (record results)
  → Response to AI
```

### Key Wiring Details

- **SSH**: Tools connect to cluster nodes using the key path and user defined in `config.py`. The `code_audit_indexer` uses `subprocess` to run remote commands via SSH.
- **IaC Integration**: The wiki planner reads `profile_infra.yaml` from the IaC directory to discover nodes and services, creating a bridge between infrastructure-as-code definitions and documentation.
- **Vector Store**: Qdrant serves as the vector database for RAG. The sync pipeline ensures it stays current with every commit, including deletions.
- **Concurrency**: `ThreadPoolExecutor` enables parallel remote execution across multiple cluster nodes, critical for cluster-wide audits.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Full Name | Why It Matters Here |
|------|-----------|---------------------|
| **RAG** | Retrieval-Augmented Generation | The Lab Runner syncs documents to Qdrant so the AI can retrieve relevant context before answering questions |
| **IaC** | Infrastructure as Code | The wiki planner reads IaC YAML files to auto-discover nodes and services for documentation |
| **SSH** | Secure Shell | All remote tool execution uses SSH to run commands on cluster nodes securely |
| **YAML** | YAML Ain't Markup Language | Configuration format for `profile_infra.yaml` and other infra definitions |
| **ID** | Identifier | Ticket dedup and max-seq ID schemes prevent collisions in automated ticketing |
| **API** | Application Programming Interface | Each tool exposes a standard interface (`TOOL_NAME`, `TOOL_DESC`, `run()`) |
| **KV** | Key-Value | The inventory and config files use key-value structures for fast lookup |

**Key Concepts:**

- **Graph-Augmented RAG** — Instead of simple text-chunk retrieval, `code_audit_indexer` builds a symbol/import/reference graph, enabling it to return only the code snippets and call-sites relevant to a specific patch. This is more precise than naive RAG.
- **TOOL SAFETY INVARIANT** — A policy gate synced with `harness_policy.MUTATING_TOOLS`. Any tool that modifies state must pass additional validation, preventing accidental destructive operations.
- **4-Phase State Machine** — PLAN → VALIDATE → EXECUTE → UPDATE_STATE. This deterministic pipeline ensures every request is classified, validated, executed, and recorded in order, with no phase skipped.
- **2-Stage Stall Abort**

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 01:23 AM EST.*
