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

The `_wiki_planner.py` module reads the IaC directory (`IAC_DIR`) to discover documentation and service subjects. It parses `profile_infra.yaml` to enumerate cluster nodes, sanitizing hostnames for safe use as wiki slugs. It also watches `docs/` for runbook and operations content.

---

## (2) What Each Component Does

### Orchestrator — 4-Phase State Machine

Refactored in commit `3b90bcc`, the orchestrator runs every request through four deterministic phases:

1. **PLAN** — Classify the incoming request and select the appropriate tool.
2. **VALIDATE** — Check arguments, paths, and safety invariants before execution. This phase enforces the **TOOL SAFETY INVARIANT**, which is synced with `harness_policy.MUTATING_TOOLS` (commit `f29edaa`). Any tool flagged as mutating must pass additional guard checks.
3. **EXECUTE** — Run the selected tool's `run(**kwargs)` entry point in a managed thread.
4. **UPDATE_STATE** — Record results, update history, and manage the token budget via `history_budget.py`.

### Watchdog & Ticket System

Hardened in commit `dac8ccd`, the watchdog implements a **2-stage stall abort**: if a tool thread exceeds its time budget, the watchdog first warns, then forcibly aborts. The ticket system now includes **ticket dedup** (preventing duplicate tickets for the same issue), **max-seq IDs** (monotonically increasing ticket identifiers), and **secret redaction** (stripping sensitive values from ticket payloads before storage).

### `code_audit_indexer.py`

This tool audits a source file across cluster nodes. It builds a **symbol/import/reference graph** over the surrounding code tree — a graph-augmented RAG index — and returns only the ranked snippets and call-sites needed to patch the file. It is strictly read-only: only `find`, `grep`, `wc`, `awk`, and `sed` are executed remotely via SSH. It uses `ThreadPoolExecutor` for parallel node scanning and imports `SSH_KEY_PATH` and `SSH_USER` from `config.py`.

### `_wiki_planner.py`

Plans wiki page generation by discovering IaC documentation. It:
- Scans `IAC_DIR / "docs"` for Markdown runbooks and operational guides.
- Parses `profile_infra.yaml` to enumerate nodes, extracting hostnames and metadata.
- Sanitizes hostnames to safe slug characters (alphanumeric, hyphens, underscores).
- Includes service subjects via `_service_subjects()` for per-service wiki pages.
- Tracks watched directories (e.g., `docs/`) for change detection.

### `_wiki_guard.py`

Provides centralized path validation, Markdown linting, and error recovery for all wiki-related operations. It ensures generated content conforms to formatting rules and that file paths are safe.

### RAG Sync Pipeline

Recent commits (`dfe0085`, `aafa184`) show the RAG sync pipeline now:
- Sends **deleted document paths** during incremental `sync_rag` to keep the vector store clean.
- Includes **OtterWiki** in `sync_rag` and syncs **Qdrant** on every commit.
- Keeps `rag_search` inline when verified lessons match, avoiding unnecessary external calls.

---

## (3) How It Is Deployed and Wired Together

### Deployment Model

The Lab Runner is not a systemd service itself — it is invoked programmatically by the AI assistant's harness. The harness imports the orchestrator, which in turn imports individual tools via `create_tool`. Configuration flows through:

- **`config.py`** — Provides `SSH_KEY_PATH` and `SSH_USER` for remote cluster access.
- **`inventory.json`** — Machine-readable node list consumed by tools that need to target specific hosts.
- **`profile_infra.yaml`** — IaC source of truth for node definitions, parsed by `_wiki_planner.py`.

### Data Flow

1. A request arrives at the harness → orchestrator **PLAN** phase selects a tool.
2. **VALIDATE** checks safety invariants against `harness_policy.MUTATING_TOOLS`.
3. **EXECUTE** dispatches to the tool's `run()` method, which may SSH into cluster nodes.
4. **UPDATE_STATE** writes results back, updates `history_budget.py` token counts, and triggers RAG sync if wiki content changed.

### Key Integration Points

- **Qdrant** — Vector database synced on every commit via `sync_rag`.
- **OtterWiki** — Wiki content source included in RAG sync.
- **IaC repo** — `profile_infra.yaml` and `docs/` serve as ground truth for wiki planning.
- **Watchdog** — Monitors tool execution threads; 2-stage abort prevents runaway processes.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **RAG** | Retrieval-Augmented Generation | The Lab Runner syncs wiki and code content into a vector store so Raphael can retrieve relevant context before answering. |
| **IaC** | Infrastructure as Code | `profile_infra.yaml` and docs are the IaC source of truth; the planner reads them to generate accurate wiki pages. |
| **SSH** | Secure Shell | All remote tool execution uses SSH with a dedicated key (`SSH_KEY_PATH`) and user. |
| **YAML** | YAML Ain't Markup Language | Configuration format for `profile_infra.yaml`; parsed by the wiki planner. |
| **API** | Application Programming Interface | Each tool exposes a standard interface (`TOOL_NAME`, `TOOL_DESC`, `run()`) acting as an internal API. |
| **KV** | Key-Value | The inventory and config files store key-value mappings for nodes and settings. |
| **ID** | Identifier | Ticket system uses max-seq IDs for unique, monotonically increasing ticket numbers. |
| **URL** | Uniform Resource Locator | Referenced in wiki content and RAG documents for linking resources. |
| **JSON** | JavaScript Object Notation | `inventory.json` provides machine-readable cluster data consumed by tools. |
| **Graph-augmented RAG** | — | `code_audit_indexer` builds a symbol/import/reference graph over code, then uses graph traversal to rank relevant snippets — more precise than flat text search. |
| **2-stage stall abort** | — | Watchdog pattern: first stage warns the thread, second stage force-kills it, preventing both false positives and runaway processes. |
| **Secret redaction** | — | Strips sensitive values

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 12:43 PM EST.*
