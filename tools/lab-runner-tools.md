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
2. **VALIDATE** — Check arguments, paths, and safety invariants before execution. This phase enforces the **TOOL SAFETY INVARIANT**, which is synced with `harness_policy.MUTATING_TOOLS` (commit `f29edaa`) to ensure no destructive action slips through unvalidated.
3. **EXECUTE** — Run the tool's `run(**kwargs)` entry point.
4. **UPDATE_STATE** — Record results, update context, and return the response.

### `code_audit_indexer.py`

A read-only audit tool that:

- Audits a source file across cluster nodes via SSH.
- Builds a **symbol / import / reference graph** over the surrounding source tree (graph-augmented RAG index).
- Returns only the ranked snippets and call-sites required to patch the file.
- Strictly uses `find`, `grep`, `wc`, `awk`, and `sed` remotely — no mutations.
- Leverages `ThreadPoolExecutor` for concurrent node scanning.
- Reads SSH credentials (`SSH_KEY_PATH`, `SSH_USER`) from `config.py`.

### `_wiki_planner.py`

Plans wiki page generation by:

- Scanning the IaC directory (`IAC_DIR / "docs"`) for Markdown runbooks and operational docs.
- Parsing `profile_infra.yaml` to discover cluster nodes and their metadata.
- Building a subject list that includes service-specific pages via `_service_subjects()`.
- Sanitizing hostnames for safe file slugs (alphanumeric + hyphens/underscores only).

### `_wiki_guard.py`

Provides centralized path validation, Markdown linting, and error recovery for all wiki-generating tools.

### `history_budget.py`

Manages conversation history and token budgets to keep context windows within limits.

### Watchdog & Ticket System

Per commit `dac8ccd`, the watchdog and ticket subsystem were hardened with:

- **2-stage stall abort** — detects and escalates stuck operations.
- **Ticket deduplication** — prevents duplicate tickets for the same issue.
- **Max-sequence IDs** — ensures monotonic, collision-free ticket identifiers.
- **Secret redaction** — strips sensitive data from ticket content before storage.

---

## (3) How It Is Deployed and Wired Together

### Data Flow

```
User Request
  → Orchestrator (PLAN → VALIDATE → EXECUTE → UPDATE_STATE)
    → Tool dispatch via create_tool()
      → Tool.run(**kwargs)
        → SSH to cluster nodes (read-only commands)
        → Local file reads (IaC docs, inventory)
        → Return structured result
```

### RAG Sync Pipeline

Per recent commits (`aafa184`, `dfe0085`, `c3af6f0`):

- **`sync_rag`** runs on every commit, indexing both the IaC repo and **OtterWiki** into **Qdrant** (vector database).
- Deleted document paths are sent during incremental sync to keep the index clean.
- When verified lessons match, `rag_search` is kept inline rather than re-querying.

### Configuration

- `config.py` holds SSH connection parameters (`SSH_KEY_PATH`, `SSH_USER`).
- `inventory.json` / `inventory.md` provide the node list consumed by tools.
- `profile_infra.yaml` (in the IaC repo) defines node hostnames and metadata, parsed by `_wiki_planner.py`.

### Safety & Policy

The `harness_policy.MUTATING_TOOLS` list defines which tools are allowed to make changes. The VALIDATE phase cross-references this list to enforce the TOOL SAFETY INVARIANT — read-only tools like `code_audit_indexer` bypass mutation checks, while any tool that writes state must be explicitly listed.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **RAG** | Retrieval-Augmented Generation | The `sync_rag` pipeline indexes docs into Qdrant so Raphael can retrieve relevant context before answering — grounding responses in real cluster state. |
| **SSH** | Secure Shell | All remote tool execution uses SSH to run read-only commands on cluster nodes without installing agents. |
| **IaC** | Infrastructure as Code | The `_wiki_planner` scans IaC docs to auto-generate wiki pages, ensuring documentation stays in sync with declared infrastructure. |
| **KV** | Key-Value | `inventory.json` is a KV store mapping hostnames to metadata; tools read it for node discovery. |
| **YAML** | YAML Ain't Markup Language | `profile_infra.yaml` defines node topology in a human-editable format parsed by the planner. |
| **API** | Application Programming Interface | Each tool exposes a standard `run(**kwargs)` interface — a mini-API contract enabling the orchestrator to dispatch uniformly. |
| **ID** | Identifier | The ticket system uses max-sequence IDs to guarantee unique, ordered references. |
| **State Machine** | Finite State Machine | The 4-phase orchestrator is a deterministic state machine — each request transitions through PLAN→VALIDATE→EXECUTE→UPDATE_STATE with no skipping phases. |
| **Graph-augmented RAG** | Symbol/Import/Reference Graph + RAG | `code_audit_indexer` doesn't just do text search — it builds a dependency graph so it can return *call-sites* and *imports*, not just matching lines. |
| **Dedup** | Deduplication | Ticket dedup prevents the watchdog from filing the same alert repeatedly, reducing noise. |
| **Qdrant** | Qdrant Vector DB | The vector database that stores RAG embeddings; synced on every commit to keep search results current. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 01:59 PM EST.*
