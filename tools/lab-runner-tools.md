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
2. **VALIDATE** — Check arguments, paths, and safety invariants before execution. This phase enforces the **TOOL SAFETY INVARIANT**, which is kept in sync with `harness_policy.MUTATING_TOOLS` (commit `f29edaa`). Any tool flagged as mutating must pass additional guard checks before proceeding.
3. **EXECUTE** — Dispatch the validated request to the selected tool's `run(**kwargs)` entry point.
4. **UPDATE_STATE** — Record results, update internal state, and prepare any follow-up actions.

This state-machine design ensures no request can skip validation or reach execution without passing safety gates.

### Watchdog & Ticket System

Hardened in commit `dac8ccd`, the watchdog monitors for stalled operations using a **2-stage stall abort** mechanism. When a tool execution exceeds its expected duration, the watchdog first attempts a soft abort, then escalates to a hard kill if the stall persists. The ticket system deduplicates alerts (preventing repeated notifications for the same issue) and assigns **max-seq IDs** for deterministic ordering. All ticket payloads undergo **secret redaction** to prevent credential leakage in logs or notifications.

### `code_audit_indexer.py` — Graph-Augmented RAG Code Audit

This tool audits a source file across cluster nodes. It:

- Builds a **symbol / import / reference graph** over the surrounding source tree.
- Returns only the **ranked snippets and call-sites** required to patch the target file.
- Is **strictly read-only**: only `find`, `grep`, `wc`, `awk`, and `sed` are executed remotely via SSH.
- Uses `ThreadPoolExecutor` for concurrent remote execution across nodes.
- Reads SSH credentials from `config.py` (`SSH_KEY_PATH`, `SSH_USER`).

### `_wiki_planner.py` — Wiki Page Planning & IaC Discovery

The wiki planner discovers documentation and service subjects for wiki page generation:

- Scans the **IaC directory** (`IAC_DIR / "docs"`) recursively for Markdown files to build a runbook index.
- Reads `profile_infra.yaml` to enumerate cluster nodes, extracting hostnames and metadata for per-node documentation sections.
- Calls `_service_subjects()` to include service-specific documentation topics.
- Sanitizes hostnames to safe filesystem characters (alphanumeric, hyphens, underscores).

### `_wiki_guard.py` — Path & Markdown Linting

Provides centralized path validation, Markdown linting, and error recovery for all wiki-related operations, ensuring generated content conforms to formatting standards.

### `history_budget.py` — Token Budget Management

Manages conversation history and token budgets to keep context windows within limits, preventing overflow during long-running sessions.

---

## (3) How It Is Deployed and Wired Together

### Deployment Model

The Lab Runner is deployed as a flat Python project at `~/lab-runner/` on the control-plane node. It is **not** a systemd service itself — it is invoked programmatically by the AI harness. Configuration is centralized in `config.py`, which holds SSH key paths and user credentials for remote node access.

### Remote Execution Flow

```
Raphael (AI) → Orchestrator → Tool.run(**kwargs)
                                  ↓
                          SSH to cluster nodes
                          (via SSH_KEY_PATH, SSH_USER)
                                  ↓
                          Read-only commands only
                          (find, grep, awk, sed, wc)
```

Tools execute remotely over SSH using the credentials in `config.py`. The `code_audit_indexer` demonstrates this pattern: it fans out read-only commands to multiple nodes concurrently via `ThreadPoolExecutor`, collects results, builds a graph index, and returns ranked output.

### RAG Sync Pipeline

Recent commits (`dfe0085`, `aafa184`, `c3af6f0`) tightened the RAG synchronization:

- **`sync_rag`** now sends deleted document paths during incremental syncs, ensuring stale entries are pruned from the vector store.
- **OtterWiki** is included in `sync_rag`, and **Qdrant** (the vector database) is synced on every commit.
- **`rag_search`** is kept inline when verified lessons match, avoiding unnecessary external calls.

### Safety Invariant Sync

Commit `f29edaa` ensures the **TOOL SAFETY INVARIANT** in the prompt is synchronized with `harness_policy.MUTATING_TOOLS`. This means any tool classified as mutating (e.g., those that write files, restart services, or modify cluster state) is automatically gated during the VALIDATE phase, requiring explicit confirmation or additional checks before execution.

### Key Data Flows

- **Inventory** (`inventory.json` / `inventory.md`) provides the canonical node list that tools reference for SSH targets.
- **IaC docs** are discovered by `_wiki_planner.py` and indexed for wiki generation.
- **Qdrant** stores vector embeddings for RAG retrieval; sync runs on every commit to keep it current.
- **Watchdog tickets** flow through a deduplication layer with secret redaction before reaching notification channels.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **RAG** | Retrieval-Augmented Generation | The Lab Runner syncs documents to Qdrant so Raphael can retrieve relevant context before answering. |
| **SSH** | Secure Shell | All remote tool execution uses SSH with key-based auth (`SSH_KEY_PATH`). |
| **IaC** | Infrastructure as Code | The `_wiki_planner` discovers IaC docs to auto-generate wiki pages from source-of-truth configs. |
| **KV** | Key-Value | `inventory.json` is a KV store mapping hostnames to cluster metadata. |
| **YAML** | YAML Ain't Markup Language | `profile_infra.yaml` defines node inventory in a human-readable format parsed by the planner. |
| **TTL** | Time-To-Live | Relevant to ticket and cache expiry in the watchdog system. |
| **OOM** | Out-Of-Memory | The `history_budget.py` helps prevent context overflow that could trigger OOM conditions. |
| **PXE** | Preboot Execution Environment | Not directly used by Lab Runner, but relevant to cluster node provisioning. |
| **AST** | Abstract Syntax Tree | The `code_audit_indexer` builds symbol/import graphs that are structurally similar to

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 05:13 AM EST.*
