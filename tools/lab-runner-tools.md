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

The orchestrator is the brain of the Lab Runner. Every incoming request flows through the four-phase state machine. The recent refactor (commit `3b90bcc`) extracted this into a clean, explicit state machine, replacing what was previously ad-hoc dispatch logic. The **TOOL SAFETY INVARIANT** (commit `f29edaa`) ensures that mutating tools are gated through `harness_policy.MUTATING_TOOLS`, preventing accidental destructive operations.

### `code_audit_indexer.py`

This tool audits a source file across cluster nodes. It builds a **symbol / import / reference graph** over the surrounding code tree — a graph-augmented RAG index — and returns only the ranked snippets and call-sites needed to patch the file. It is strictly **read-only**: only `find`, `grep`, `wc`, `awk`, and `sed` are executed remotely via SSH. It uses `ThreadPoolExecutor` for concurrent node scanning and imports `SSH_KEY_PATH` and `SSH_USER` from `config.py` for remote access.

### `_wiki_planner.py`

The wiki planner discovers and plans documentation pages. It scans the IaC (Infrastructure as Code) directory for Markdown docs under `docs/`, reads `profile_infra.yaml` to enumerate cluster nodes, and generates wiki page slugs for each subject. It also includes service-specific subjects via `_service_subjects()`. The planner feeds the wiki generation pipeline by identifying which pages need to exist and what source material backs them.

### `_wiki_guard.py`

A centralized guard that handles path validation, Markdown linting, and error recovery for wiki operations. It prevents malformed paths and ensures generated content conforms to formatting standards.

### `history_budget.py`

Manages conversation history and token budgets, ensuring the AI assistant stays within context window limits by trimming or summarizing older interactions.

### RAG Sync Pipeline

Recent commits (`dfe0085`, `aafa184`, `c3af6f0`) show the RAG sync pipeline has been hardened:

- **Deleted document paths** are now sent during incremental `sync_rag`, keeping the vector store clean.
- **OtterWiki** is included in `sync_rag`, and **Qdrant** is synced on every commit.
- `rag_search` stays inline when verified lessons match, reducing unnecessary round-trips.

---

## (3) How It Is Deployed and Wired Together

### SSH-Based Remote Execution

The Lab Runner operates from the control plane and reaches cluster nodes via SSH. The `config.py` module centralizes `SSH_KEY_PATH` and `SSH_USER`, which tools like `code_audit_indexer` import directly. Remote commands are constructed using `shlex` for safe argument escaping and executed via `subprocess`.

### IaC Integration

The `_wiki_planner.py` reads `profile_infra.yaml` from the IaC directory to discover cluster nodes. It parses the `nodes` key (supporting both dict and list formats), sanitizes hostnames, and generates wiki page entries for each node and service. This creates a direct link between the declarative IaC state and the documentation layer.

### Tool Registration & Dispatch

Each tool module exposes three attributes:

- `TOOL_NAME` — unique string identifier
- `TOOL_DESC` — human-readable description with argument schema
- `run(**kwargs)` — the entry point

The orchestrator's `create_tool` gate uses these to match requests to tools. The safety invariant (commit `f29edaa`) syncs with `harness_policy.MUTATING_TOOLS` to ensure destructive operations are explicitly gated.

### Watchdog & Ticket Hardening

Commit `dac8ccd` added a **2-stage stall abort** to the watchdog system, ticket deduplication, max-sequence IDs, and secret redaction — ensuring long-running operations don't hang indefinitely and that sensitive data is scrubbed from logs and tickets.

### Data Flow Summary

```
User Request → Orchestrator (PLAN)
  → Tool Selection (create_tool gate + safety check)
  → Argument Validation (VALIDATE)
  → Remote SSH Execution or Local Python (EXECUTE)
  → Result Recording + Context Update (UPDATE_STATE)
  → RAG Sync (Qdrant vector store updated on commit)
```

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **IaC** | Infrastructure as Code | The `_wiki_planner` reads IaC YAML files to auto-generate documentation, keeping docs in sync with declared infrastructure. |
| **RAG** | Retrieval-Augmented Generation | The Lab Runner syncs documents into Qdrant so Raphael can retrieve relevant context when answering questions or writing code. |
| **SSH** | Secure Shell | All remote tool execution uses SSH with key-based auth configured in `config.py`. |
| **YAML** | YAML Ain't Markup Language | The IaC configuration format (`profile_infra.yaml`) that the wiki planner parses for node discovery. |
| **API** | Application Programming Interface | Each tool exposes a standardized interface (`TOOL_NAME`, `TOOL_DESC`, `run()`) acting as an internal API. |
| **ID** | Identifier | Ticket IDs use max-sequence numbering (commit `dac8ccd`) to prevent collisions. |
| **KV** | Key-Value | The inventory files (`inventory.json`, `inventory.md`) serve as key-value stores mapping hostnames to metadata. |
| **State Machine** | — | A design pattern where the orchestrator moves through defined phases (PLAN→VALIDATE→EXECUTE→UPDATE_STATE), making behavior predictable and debuggable. |
| **Graph-Augmented RAG** | — | `code_audit_indexer` builds a symbol/import/reference graph over code, then uses graph traversal to rank relevant snippets — more precise than flat text search. |
| **Vector Store** | — | Qdrant is the vector database that stores document embeddings for RAG retrieval, synced on every commit. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 06:26 AM EST.*
