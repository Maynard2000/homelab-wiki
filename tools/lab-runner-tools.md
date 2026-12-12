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
2. **VALIDATE** — Check arguments, paths, and safety invariants before execution. This phase enforces the **TOOL SAFETY INVARIANT**, which was synced with `harness_policy.MUTATING_TOOLS` in commit `f29edaa` to ensure that any tool flagged as mutating is gated behind explicit confirmation.
3. **EXECUTE** — Dispatch the selected tool's `run(**kwargs)` in a managed thread.
4. **UPDATE_STATE** — Record results, update history, and manage token budgets via `history_budget.py`.

This state machine guarantees that no tool executes without passing validation, and that mutating operations are explicitly tracked.

### `code_audit_indexer.py` — Graph-Augmented RAG Code Audit

This tool audits a source file across cluster nodes. It builds a **symbol / import / reference graph** over the surrounding code tree and returns only the ranked snippets and call-sites needed to patch the file. Key design points:

- **Strictly read-only**: only `find`, `grep`, `wc`, `awk`, and `sed` are executed remotely.
- Uses `ThreadPoolExecutor` for parallel remote execution across nodes.
- Imports `SSH_KEY_PATH` and `SSH_USER` from `config.py` for cluster access.
- Returns structured JSON with ranked snippets rather than raw file dumps, keeping token usage minimal.

### `_wiki_planner.py` — Wiki Page Planning & IaC Discovery

This internal module discovers documentation and service subjects for wiki generation:

- Scans `IAC_DIR / "docs"` for Markdown runbooks (e.g., `runbooks/04-operations-and-roadmap.md`).
- Reads `profile_infra.yaml` to enumerate cluster nodes and generate per-node wiki subjects.
- Sanitizes hostnames for safe filenames (alphanumeric + hyphens/underscores only).
- Includes `_service_subjects()` to auto-discover service-specific documentation.

### `_wiki_guard.py` — Path & Markdown Linting

Provides centralized path validation and Markdown linting with error recovery, ensuring wiki output is well-formed before publication.

### `history_budget.py` — Token Budget Management

Tracks conversation history length and manages token budgets to prevent context overflow during long sessions.

### Watchdog & Ticket System

Per commit `dac8ccd`, the watchdog and ticket subsystem received hardening:

- **2-stage stall abort**: The watchdog detects hung operations and can abort in two stages (warning then kill).
- **Ticket dedup**: Prevents duplicate tickets from being filed for the same issue.
- **Max-seq IDs**: Ticket IDs use a maximum sequence number to avoid collisions.
- **Secret redaction**: Sensitive data is automatically redacted from ticket content.

---

## (3) How It Is Deployed and Wired Together

### Deployment Model

The Lab Runner is **not** a systemd service. It runs as a Python process invoked by the AI assistant's harness. The directory `~/lab-runner/` is deployed via the IaC repository and synced to the control-plane node.

### Data Flow

```
User Request
    → Orchestrator (PLAN → VALIDATE → EXECUTE → UPDATE_STATE)
        → Tool dispatch via create_tool()
            → Tool.run(**kwargs)
                → Remote SSH (code_audit_indexer)
                → Local file I/O (wiki tools)
                → RAG sync (Qdrant)
```

### RAG Sync Pipeline

Per recent commits (`aafa184`, `dfe0085`):

- `sync_rag` now includes **OtterWiki** content in its indexing scope.
- Qdrant is synced on every commit to keep the vector store current.
- Deleted document paths are sent during incremental sync to remove stale vectors.
- `rag_search` is kept inline when verified lessons match, avoiding redundant lookups.

### Configuration

- **SSH access**: `config.py` holds `SSH_KEY_PATH` and `SSH_USER` for cluster-wide remote execution.
- **Inventory**: `inventory.json` provides the machine-readable node list that tools iterate over.
- **IaC integration**: `_wiki_planner.py` reads `profile_infra.yaml` from the IaC directory to discover nodes and services.

### Safety Invariants

The `TOOL SAFETY INVARIANT` (synced in `f29edaa`) cross-references `harness_policy.MUTATING_TOOLS` to ensure any tool that modifies state is:
- Explicitly identified as mutating
- Gated behind the VALIDATE phase
- Logged in the UPDATE_STATE phase for audit

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **RAG** | Retrieval-Augmented Generation | The Lab Runner syncs wiki/docs into Qdrant so Raphael can retrieve relevant context before answering. |
| **IaC** | Infrastructure as Code | The `_wiki_planner` reads IaC YAML files to auto-discover nodes and services for documentation. |
| **SSH** | Secure Shell | Remote execution protocol used by `code_audit_indexer` to run read-only commands across cluster nodes. |
| **JSON** | JavaScript Object Notation | Machine-readable format for `inventory.json` and tool output. |
| **YAML** | YAML Ain't Markup Language | Configuration format for `profile_infra.yaml` node definitions. |
| **I/O** | Input/Output | File and network operations performed by tools. |
| **API** | Application Programming Interface | The `run(**kwargs)` interface each tool exposes to the orchestrator. |
| **KV** | Key-Value | The inventory and config files act as key-value stores for cluster metadata. |
| **TTL** | Time To Live | Relevant to RAG sync — deleted documents must have their vectors removed to avoid stale results. |
| **State Machine** | — | A computational model where the orchestrator moves through fixed phases (PLAN→VALIDATE→EXECUTE→UPDATE_STATE), ensuring deterministic, auditable tool execution. |
| **Graph-Augmented RAG** | — | Instead of simple vector similarity, `code_audit_indexer` builds a symbol/import/reference graph to rank code snippets by structural relevance, not just semantic similarity. |
| **Dedup** | Deduplication | The ticket system prevents duplicate tickets, reducing noise and redundant alerts. |
| **Secret Redaction** | — | Automatic removal of

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 09:37 PM EST.*
