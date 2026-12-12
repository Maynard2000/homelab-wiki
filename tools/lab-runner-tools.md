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

Configuration in `config.py` exposes two critical constants used by every remote-execution tool:

- **`SSH_KEY_PATH`** — the private key used for passwordless SSH to all cluster nodes.
- **`SSH_USER`** — the remote username applied on every `ssh` invocation.

The `_wiki_planner.py` module reads the IaC directory (`IAC_DIR`) to discover documentation and service subjects. It parses `profile_infra.yaml` to enumerate cluster nodes, sanitizing hostnames for safe use as wiki slugs. It also watches `docs/` for runbook and operations content.

---

## (2) What Each Component Does

### Orchestrator — 4-Phase State Machine

Refactored in recent commits (`3b90bcc`), the orchestrator now runs a strict **4-phase state machine**:

1. **PLAN** — Classify the incoming request and select the appropriate tool.
2. **VALIDATE** — Check arguments, permissions, and safety invariants against `harness_policy.MUTATING_TOOLS`.
3. **EXECUTE** — Dispatch the tool's `run(**kwargs)` in a managed thread.
4. **UPDATE_STATE** — Record results, update history budget, and persist any side effects.

This separation ensures that mutating tools are gated through an explicit validation phase, preventing accidental destructive operations. The **TOOL SAFETY INVARIANT** (synced in commit `f29edaa`) cross-references the tool registry against `harness_policy.MUTATING_TOOLS` to enforce a hard allowlist before any state-changing action proceeds.

### `_wiki_planner.py` — Wiki Page Planner

This internal module serves two roles:

- **IaC Discovery**: It reads `profile_infra.yaml` from the IaC directory, extracts the `nodes` mapping, and generates a safe slug for each hostname (stripping non-alphanumeric characters except `-` and `_`). These slugs become wiki page identifiers.
- **Doc Watching**: It globs `IAC_DIR / "docs"` for `*.md` files and registers them as watchable subjects (e.g., `runbooks/04-operations-and-roadmap.md`). This feeds the wiki generation pipeline with up-to-date operational content.

It also calls `_service_subjects()` to enumerate additional service-level documentation targets beyond raw node hostnames.

### `_wiki_guard.py` — Path & Markdown Guard

A centralized safety layer that validates file paths and Markdown structure before any wiki write operation. It catches malformed links, broken slugs, and path-traversal attempts, providing error recovery so a single bad page doesn't corrupt the wiki build.

### `code_audit_indexer.py` — Graph-Augmented RAG Audit

This tool audits a source file across cluster nodes by:

1. **Remote grep/find** — Using only read-only commands (`find`, `grep`, `wc`, `awk`, `sed`) over SSH.
2. **Symbol/Import/Reference Graph** — Building a dependency graph of the file's symbols, imports, and call-sites across the tree.
3. **Ranked Snippet Return** — Returning only the relevant code snippets and call-sites needed to patch the target file, minimizing token usage.

It uses `ThreadPoolExecutor` for concurrent remote execution across nodes, making cluster-wide audits fast.

### `history_budget.py` — Token Budget Manager

Manages the conversation history budget, ensuring that context windows don't overflow. It tracks token counts and prunes or summarizes older history when approaching limits.

---

## (3) How It Is Deployed and Wired Together

### Deployment Model

The Lab Runner is **not** a systemd service. It runs as a Python process invoked by the AI assistant's harness at request time. The directory `~/lab-runner/` is deployed via the IaC pipeline (Ansible playbooks push the tool suite to the control-plane node).

### Data Flow

```
User Request
    │
    ▼
┌──────────────────────┐
│  Orchestrator        │
│  PLAN→VALIDATE→      │
│  EXECUTE→UPDATE_STATE│
└──────────┬───────────┘
           │ dispatch
           ▼
┌──────────────────────┐
│  Tool Module         │
│  run(**kwargs)       │
└──────────┬───────────┘
           │ SSH (if remote)
           ▼
┌──────────────────────┐
│  Cluster Nodes       │
│  (read-only exec)    │
└──────────────────────┘
```

### Key Integration Points

- **SSH**: All remote tools use `config.SSH_KEY_PATH` and `config.SSH_USER` to connect to cluster nodes. No passwords are stored.
- **IaC Directory**: `_wiki_planner.py` reads `profile_infra.yaml` and `docs/` from the IaC repo to stay synchronized with infrastructure state.
- **RAG Sync**: Recent commits (`dfe0085`, `aafa184`) ensure that `sync_rag` includes OtterWiki content and sends deleted document paths during incremental syncs, keeping the vector store (Qdrant) consistent with the wiki.
- **Safety Policy**: The `harness_policy.MUTATING_TOOLS` list is the single source of truth for which tools are allowed to mutate state. The VALIDATE phase enforces this.

### Watchdog & Ticket Hardening

Recent commits (`dac8ccd`) added:
- **2-stage stall abort** — The watchdog detects hung tool executions and aborts in two stages (warning then kill).
- **Ticket dedup** — Prevents duplicate tickets from being filed for the same issue.
- **Max-seq IDs** — Ensures ticket IDs use a bounded sequence to avoid unbounded growth.
- **Secret redaction** — Strips sensitive values from logs and ticket bodies before persistence.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **IaC** | Infrastructure as Code | The `_wiki_planner` reads IaC files (`profile_infra.yaml`, `docs/`) to auto-generate wiki pages — the wiki stays in sync with declared infrastructure. |
| **RAG** | Retrieval-Augmented Generation | The `code_audit_indexer` builds a graph-augmented RAG index; `sync_rag` keeps the vector store current so Raphael can retrieve relevant code context. |
| **SSH** | Secure Shell | Every remote tool execution uses SSH with key-based auth (`SSH_KEY_PATH`) — no passwords, fully auditable. |
| **YAML** | YAML Ain't Markup Language | `profile_infra.yaml`

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 04:29 PM EST.*
