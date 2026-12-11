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
2. **VALIDATE** — Check arguments, paths, and safety invariants before execution. This phase enforces the **TOOL SAFETY INVARIANT**, which was synced with `harness_policy.MUTATING_TOOLS` in commit `f29edaa`. Any tool classified as mutating must pass explicit safety checks before proceeding.
3. **EXECUTE** — Run the selected tool's `run(**kwargs)` entry point in a managed thread.
4. **UPDATE_STATE** — Record results, update internal state, and return the response.

This state machine guarantees that no tool executes without passing validation, and that mutating operations are gated by policy.

### `code_audit_indexer.py` — Graph-Augmented RAG Code Audit

This tool audits a source file across cluster nodes. It:

- Builds a **symbol / import / reference graph** over the surrounding source tree.
- Returns only the **ranked snippets and call-sites** needed to patch the target file.
- Is **strictly read-only**: only `find`, `grep`, `wc`, `awk`, and `sed` are executed remotely via SSH.
- Uses `ThreadPoolExecutor` for concurrent node scanning.
- Reads SSH credentials (`SSH_KEY_PATH`, `SSH_USER`) from `config.py`.

### `_wiki_planner.py` — Wiki Page Planning & IaC Discovery

This internal module handles wiki page generation planning. It:

- Discovers documentation by scanning `IAC_DIR / "docs"` for Markdown files via `rglob("*.md")`.
- Parses `profile_infra.yaml` to extract node hostnames and metadata, generating safe slug identifiers for each node.
- Includes runbook subjects (e.g., `runbooks/04-operations-and-roadmap.md`) and service subjects via `_service_subjects()`.
- References `history_budget.py` and other runner modules for context management.

### `_wiki_guard.py` — Path & Markdown Linting

Provides centralized path validation, Markdown linting, and error recovery for all wiki-related operations. Acts as a safety layer preventing malformed paths or broken Markdown from propagating.

### `config.py` — Runner Configuration

Stores SSH connection parameters (`SSH_KEY_PATH`, `SSH_USER`) used by all tools that need remote cluster access.

### `history_budget.py` — Token Budget Management

Manages conversation history and token budgets to keep context windows within limits during AI-assisted operations.

---

## (3) How It Is Deployed and Wired Together

### Deployment Model

The Lab Runner is deployed as a flat Python project at `~/lab-runner/` on the control-plane node. It is **not** a systemd service itself — it is invoked programmatically by the AI harness. Tools are imported as Python modules and called via the orchestrator's dispatch logic.

### Remote Execution Flow

```
Raphael (AI) → Orchestrator → Tool.run(**kwargs)
                                    ↓
                          SSH to cluster nodes
                          (via config.py credentials)
                                    ↓
                          Read-only commands executed
                          (find, grep, awk, sed)
                                    ↓
                          Results returned & ranked
```

### RAG Sync Pipeline

Recent commits (`dfe0085`, `aafa184`) show the RAG sync pipeline:

- `sync_rag` now sends **deleted document paths** during incremental syncs, ensuring stale entries are pruned.
- **OtterWiki** is included in `sync_rag`, and **Qdrant** (vector database) is synced on every commit.
- `rag_search` is kept inline when verified lessons match, avoiding redundant lookups.

### Safety & Hardening

Commit `dac8ccd` introduced several hardening measures:

- **2-stage stall abort** in the watchdog — prevents hung operations from blocking the pipeline.
- **Ticket dedup** — prevents duplicate tickets from being created.
- **Max-seq IDs** — ensures monotonic ticket identifiers.
- **Secret redaction** — sensitive data is stripped from logs and outputs.

### Key Ports & Dependencies

| Component | Role |
|-----------|------|
| Qdrant | Vector DB for RAG embeddings |
| SSH (port 22) | Remote node access |
| `profile_infra.yaml` | Node inventory source of truth |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **RAG** | Retrieval-Augmented Generation | The Lab Runner syncs documents to Qdrant so Raphael can retrieve relevant context before answering — the core knowledge pipeline. |
| **SSH** | Secure Shell | All remote tool execution uses SSH to run read-only commands on cluster nodes without installing agents. |
| **IaC** | Infrastructure as Code | The `_wiki_planner` discovers IaC docs and `profile_infra.yaml` to understand cluster topology programmatically. |
| **YAML** | YAML Ain't Markup Language | Configuration format for `profile_infra.yaml` — human-readable node definitions parsed by the planner. |
| **API** | Application Programming Interface | Each tool exposes a standard interface (`TOOL_NAME`, `TOOL_DESC`, `run()`) — a mini-API contract. |
| **DB** | Database | Qdrant serves as the vector database storing embeddings for RAG retrieval. |
| **ID** | Identifier | Max-seq IDs ensure tickets have unique, monotonically increasing identifiers. |
| **KV** | Key-Value | The inventory files (`inventory.json`, `inventory.md`) act as key-value stores mapping hostnames to metadata. |
| **State Machine** | Finite State Machine | The 4-phase orchestrator (PLAN→VALIDATE→EXECUTE→UPDATE_STATE) is a deterministic state machine preventing unvalidated execution. |
| **Graph-Augmented RAG** | Symbol/Import/Reference Graph + RAG | `code_audit_indexer` builds a dependency graph over source code, then uses RAG to rank relevant snippets — more precise than plain text search. |
| **Token Budget** | Context Window Budget | `history_budget.py` manages how much conversation history fits in the AI's context window, preventing overflow. |
| **Slug** | URL-safe identifier string | `_wiki_planner` generates slugs from hostnames (alphanumeric + hyphens) for safe file paths and references. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 05:44 PM EST.*
