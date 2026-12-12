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
4. **UPDATE_STATE** — Record results, update internal state, and handle post-execution bookkeeping.

This state-machine design ensures no request can skip validation, even if the tool is destructive.

### Tool Safety & Watchdog Hardening

Commit `dac8ccd` introduced several hardening measures:

- **2-Stage Stall Abort** — The watchdog monitors tool execution. If a tool stalls, a two-stage abort sequence fires: first a soft timeout warning, then a hard kill, preventing hung threads from blocking the orchestrator.
- **Ticket Dedup** — Duplicate tickets are suppressed so the same issue isn't filed repeatedly.
- **Max-Sequence IDs** — Ticket IDs use a bounded sequence to prevent unbounded growth.
- **Secret Redaction** — Sensitive values (SSH keys, tokens) are automatically redacted from any output or log before being surfaced.

### `code_audit_indexer` — Graph-Augmented RAG Code Audit

This tool audits a source file across cluster nodes. It:

- Builds a **symbol / import / reference graph** over the surrounding source tree.
- Returns only the **ranked snippets and call-sites** needed to patch the target file.
- Is **strictly read-only**: only `find`, `grep`, `wc`, `awk`, and `sed` are executed remotely via SSH.
- Uses `ThreadPoolExecutor` for concurrent remote execution across nodes.
- Reads SSH credentials from `config.py` (`SSH_KEY_PATH`, `SSH_USER`).

### `_wiki_planner` — Wiki Page Planning & IaC Discovery

The wiki planner discovers documentation and service subjects for wiki page generation:

- Scans `IAC_DIR / "docs"` for Markdown runbooks and operational docs.
- Parses `profile_infra.yaml` to enumerate cluster nodes, extracting hostnames and metadata for each node.
- Generates safe slug identifiers from hostnames (alphanumeric + hyphens/underscores only).
- Includes service subject discovery via `_service_subjects()` for automated service documentation.

### `_wiki_guard` — Path Linting & Error Recovery

Provides centralized Markdown linting, path validation, and error recovery for all wiki operations, ensuring generated pages don't contain broken links or invalid paths.

### `history_budget.py` — Token Budget Management

Manages the conversation history and token budget, ensuring the AI assistant stays within context window limits by pruning or summarizing older exchanges.

---

## (3) How It Is Deployed and Wired Together

### Deployment Model

The Lab Runner is **not** a systemd service. It runs as a Python process invoked by the AI harness. The directory tree is deployed directly to `~/lab-runner/` on the control-plane node. Configuration is centralized in `config.py`, which holds:

- `SSH_KEY_PATH` — Path to the SSH private key used for remote node access.
- `SSH_USER` — The username for SSH connections to cluster nodes.

### Tool Interface Contract

Every tool module follows a strict contract:

```python
TOOL_NAME = "tool_name"          # Unique identifier string
TOOL_DESC  = "Description..."   # Human-readable description
def run(**kwargs): ...           # Entry point accepting keyword args
```

The orchestrator's `create_tool` gate uses these strings to route requests. Tools are loaded dynamically from `~/lab-runner/tools/`.

### Data Flow

1. **Request arrives** → Orchestrator classifies it in the PLAN phase.
2. **Tool selected** → `create_tool` gate instantiates the module.
3. **VALIDATE** → Safety invariants checked against `harness_policy.MUTATING_TOOLS`.
4. **EXECUTE** → `run(**kwargs)` called; for remote tools, SSH commands execute on cluster nodes.
5. **UPDATE_STATE** → Results stored, watchdog timers reset, ticket system updated if needed.

### RAG Sync Integration

Recent commits (`dfe0085`, `aafa184`) added incremental RAG synchronization:

- `sync_rag` now sends **deleted document paths** during incremental syncs, ensuring stale entries are purged.
- **OtterWiki** is included in `sync_rag`, and **Qdrant** (the vector database) is synced on every commit.
- `rag_search` is kept inline when verified lessons match, avoiding unnecessary external calls.

### IaC Integration

The `_wiki_planner` reads `profile_infra.yaml` from the IaC directory to discover cluster topology. This means the wiki system stays in sync with the declarative infrastructure definitions — any node added to the Ansible inventory automatically becomes discoverable by the wiki planner.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **RAG** | Retrieval-Augmented Generation | The Lab Runner syncs documents to Qdrant so Raphael can retrieve relevant context before answering. |
| **SSH** | Secure Shell | All remote tool execution uses SSH with key-based auth configured in `config.py`. |
| **IaC** | Infrastructure as Code | The wiki planner reads IaC YAML files to discover cluster nodes, keeping docs in sync with declarative config. |
| **KV** | Key-Value | `inventory.json` and config files use key-value structures for fast lookup. |
| **YAML** | YAML Ain't Markup Language | `profile_infra.yaml` defines cluster topology in human-readable YAML format. |
| **ID** | Identifier | Ticket IDs use max-sequence bounding to prevent unbounded growth. |
| **API** | Application Programming Interface | Each tool exposes a standard interface (`TOOL_NAME`, `run()`) acting as an internal API. |
| **OOM** | Out of Memory | The watchdog's 2-stage stall abort helps prevent runaway processes that could cause OOM conditions. |
| **TTL** | Time to Live | The watchdog timeouts act as TTLs on tool execution, killing stale threads. |
| **State

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 08:58 AM EST.*
