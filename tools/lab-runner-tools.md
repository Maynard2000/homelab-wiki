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
| `~/lab-runner/tools/_wiki_guard.py` | Centralized path/Markdown linting & error recovery |
| `~/lab-runner/tools/_wiki_planner.py` | Wiki page planning & IaC doc discovery |
| `~/lab-runner/tools/code_audit_indexer.py` | Graph-augmented RAG code audit tool |
| `~/lab-runner/history_budget.py` | History/token budget management |

The orchestrator implements a **4-phase state machine** (recently refactored in commit `3b90bcc`):

1. **PLAN** — Classify the incoming request and select the appropriate tool.
2. **VALIDATE** — Check arguments, paths, and safety invariants before execution.
3. **EXECUTE** — Run the tool's `run(**kwargs)` entry point.
4. **UPDATE_STATE** — Record results, update context, and decide next steps.

The `create_tool` gate is context-aware: it only fires when the user explicitly asks to create, build, or make a new tool. The harness caps consecutive tool parse/lint errors at **2 retries** before aborting, preventing runaway loops. A **TOOL SAFETY INVARIANT** (commit `f29edaa`) synchronizes the safety policy with `harness_policy.MUTATING_TOOLS`, ensuring destructive operations are gated.

---

## (2) Available Tools

### Cluster & Node Inspection

| Tool | What It Does |
|------|--------------|
| `audit_node` | Safe read-only baseline and disk audit on a target node |
| `check_docker` | Docker service status and resource usage |
| `code_audit_indexer` | Audits a source file across cluster nodes, builds a symbol/import/reference graph, and returns ranked snippets and call-sites needed to patch it |

### Knowledge & Wiki

| Tool | What It Does |
|------|--------------|
| `_wiki_planner` | Discovers IaC docs, service subjects, and node profiles to plan wiki page generation |
| `_wiki_guard` | Lints Markdown, validates paths, and recovers from formatting errors |
| `sync_rag` | Synchronizes wiki content (including OtterWiki) into the Qdrant vector store on every commit |
| `rag_search` | Inline retrieval-augmented search when verified lessons match |

### Operations & Safety

| Tool | What It Does |
|------|--------------|
| `watchdog` | 2-stage stall abort with ticket dedup and max-seq IDs |
| `tickets` | Ticket management with deduplication and secret redaction |

---

## (3) How It Is Deployed and Wired Together

### Tool Module Interface

Every tool module follows a strict contract:

- **`TOOL_NAME`** — A unique string identifier (e.g., `"code_audit_indexer"`).
- **`TOOL_DESC`** — A human-readable description including argument signatures.
- **`run(**kwargs)`** — The entry point that executes the tool's logic.

The orchestrator imports these modules dynamically, classifies the user's intent, and routes to the correct tool.

### Remote Execution Model

Tools like `code_audit_indexer` execute commands on remote cluster nodes via SSH. The tool uses `SSH_KEY_PATH` and `SSH_USER` from `config.py` to authenticate. It is **strictly read-only**: only `find`, `grep`, `wc`, `awk`, and `sed` are executed remotely. Results are aggregated using `ThreadPoolExecutor` for parallel node coverage.

### Graph-Augmented RAG Indexing

The `code_audit_indexer` builds a **symbol/import/reference graph** over the source tree surrounding a target file. It returns only the ranked snippets and call-sites required to patch the file, minimizing context window usage. This is a graph-augmented approach to RAG — instead of flat vector similarity, it traverses dependency edges to find relevant code.

### Wiki & RAG Sync Pipeline

The `_wiki_planner` tool discovers documentation by scanning:

- `IAC_DIR / "docs"` for runbooks and operational guides
- `profile_infra.yaml` for node definitions and service subjects
- Service-specific subject directories

On every commit, `sync_rag` pushes updated wiki content (including OtterWiki pages) into **Qdrant** (the vector database), keeping the RAG index current. Deleted document paths are sent during incremental sync to prevent stale entries.

### Safety & Hardening

Recent hardening (commit `dac8ccd`) added:

- **2-stage stall abort** in the watchdog — detects both immediate hangs and gradual stalls
- **Ticket dedup** — prevents duplicate tickets from repeated failures
- **Max-seq IDs** — ensures ticket IDs are monotonically increasing
- **Secret redaction** — strips credentials from log output and ticket bodies

The **TOOL SAFETY INVARIANT** ensures that any tool classified as mutating in `harness_policy.MUTATING_TOOLS` requires explicit confirmation before execution.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **RAG** | Retrieval-Augmented Generation | The Lab Runner syncs wiki content into Qdrant so Raphael can retrieve relevant context before answering questions |
| **SSH** | Secure Shell | All remote tool execution uses SSH to run read-only commands on cluster nodes |
| **IaC** | Infrastructure as Code | The `_wiki_planner` scans IaC directories to discover documentation and node profiles |
| **KV** | Key-Value | The orchestrator's cache architecture stores tool results as key-value pairs for efficient context reuse |
| **YAML** | YAML Ain't Markup Language | Node profiles and service definitions are stored in `profile_infra.yaml` |
| **API** | Application Programming Interface | Each tool exposes a standard `run(**kwargs)` interface — a simple API contract |
| **ID** | Identifier | Tickets use max-seq IDs to ensure uniqueness and ordering |
| **Qdrant** | Qdrant Vector DB | The vector database that stores embeddings for RAG search |
| **State Machine** | Finite State Machine | The 4-phase execution model (PLAN→VALIDATE→EXECUTE→UPDATE_STATE) ensures predictable, safe tool dispatch |
| **Dedup** | Deduplication | Prevents the same alert or failure from generating multiple tickets |
| **Graph-Augmented RAG** | Graph-enhanced Retrieval-Augmented Generation | Instead of flat vector search, traverses symbol/import/reference graphs to find contextually relevant code snippets |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 02:41 AM EST.*
