# Wiki Automation & Curation Tools

## Overview

The Wiki Automation & Curation Tools are a suite of Python-based utilities that keep the homelab's internal wiki (**OtterWiki**) continuously up to date. Rather than requiring manual documentation effort, these tools inspect recent Git commits across the lab's infrastructure repositories, pull relevant context from a RAG (Retrieval-Augmented Generation) knowledge base, and then use an LLM — prompted as *"Raphael, sole author of wiki.home"* — to synthesize or update wiki pages automatically. The system runs on the `agx-orin` machine and supports both one-shot manual steps and a background curation loop that works through subjects one at a time.

Recent development has focused on four areas:

- **Syncing the TOOL SAFETY INVARIANT** with `harness_policy.MUTATING_TOOLS`
- **Hardening the watchdog and ticket engine** with 2-stage stall abort, ticket dedup, max-seq IDs, and secret redaction
- **Refactoring the harness** into a 4-phase state machine (PLAN → VALIDATE → EXECUTE → UPDATE_STATE)
- **Wiring OtterWiki into `sync_rag`** with deleted-document path propagation on every commit

---

## What Is Installed / Configured

| Component | Location | Purpose |
|---|---|---|
| `curate_wiki.py` | `lab-runner/tools/` | Main entry point; orchestrates all curation actions |
| `_wiki_planner.py` | `lab-runner/tools/` | Builds LLM prompts, detects Git changes, synthesizes content |
| `_wiki_architect.py` | `lab-runner/tools/` | Loads subject manifest, optimizes wiki taxonomy |
| `wiki_manage.py` | `lab-runner/tools/` | Low-level wiki CRUD (create, read, delete pages) |
| `wiki_write.py` | `lab-runner/tools/` | Publishes new or updated wiki pages to OtterWiki |
| `wiki_search.py` | `lab-runner/tools/` | Searches OtterWiki pages by keyword |
| `sync_rag.py` | `lab-runner/` | Syncs wiki content into the Qdrant vector store |
| `capability_gate.py` | `lab-runner/` | Intent classifier; gates tool calls by safety policy |

---

## What Each Service / Component Does

### `curate_wiki.py` — The Orchestrator

This is the top-level entry point. When the LLM is asked to "curate the wiki" or discover new subjects, it calls `curate_wiki` with `{"action": "curate"}`. This triggers:

1. **Subject discovery** — scans Git history across infrastructure repos for undocumented changes
2. **Page synthesis** — builds an LLM prompt with RAG context and generates or updates a wiki page (always including a Learning Corner / TLA glossary)
3. **Homepage update** — refreshes `home.md` to reflect the current wiki index
4. **RAG re-index** — pushes updated content into the vector store so future queries can retrieve it

It also tracks per-subject state (last curated timestamp, pending status, last error) so the curation loop can work through subjects methodically without duplicating effort.

### `_wiki_planner.py` — Prompt Builder & Change Detector

Inspects recent Git commits, diffs, and file metadata to determine what has changed. It assembles the LLM prompt with:

- The existing wiki page (if one exists) for context
- Relevant RAG search results from Qdrant
- Instructions enforcing the page format (headings, mobile tables, TLA glossary)

### `_wiki_architect.py` — Taxonomy Manager

Loads the subject manifest (a structured list of wiki topics) and optimizes the wiki's taxonomy — deciding which subjects exist, how they relate, and whether new subjects should be created or old ones merged.

### `wiki_write.py` & `wiki_manage.py` — CRUD Layer

`wiki_write.py` publishes new or updated pages to OtterWiki. `wiki_manage.py` provides lower-level create, read, and delete operations. Both are registered as **mutating tools** in the capability gate, meaning they require explicit safety checks before execution.

### `sync_rag.py` — Vector Store Sync

On every commit, this script syncs OtterWiki content into **Qdrant** (the vector database). Recent changes ensure that:

- OtterWiki is included in `sync_rag` runs
- **Deleted document paths** are propagated so stale vectors are removed
- Qdrant is re-synced on every commit to prevent drift

### `capability_gate.py` — Safety Gate

Classifies the intent of an incoming request and determines which tools are available. It distinguishes between:

- **Read-only tools** (`read_file`, `repo_map`, `grep_repo`, `search_output`, `find_tool`)
- **Mutating tools** (`wiki_write`, `wiki_manage`, `restart_service`, `update_topology_cfg`, `create_tool`, `save_skill`, `reset_sandbox`)

If a request matches a mutating tool, the gate flags it and enforces additional safety checks. The recent commit syncing `TOOL SAFETY INVARIANT` with `harness_policy.MUTATING_TOOLS` ensures the gate's list stays in lockstep with the harness's authoritative policy.

---

## How It Is Deployed & Wired Together

### Data Flow

```
Git Commits → _wiki_planner.py (detect changes)
                → sync_rag.py (pull context from Qdrant)
                → LLM (synthesize page via Raphael persona)
                → wiki_write.py (publish to OtterWiki)
                → sync_rag.py (re-index updated pages into Qdrant)
```

### Harness Integration

The harness runs a **4-phase state machine** on every tool invocation:

1. **PLAN** — determine what action is needed
2. **VALIDATE** — check against safety policy (`capability_gate.py`, `harness_policy.MUTATING_TOOLS`)
3. **EXECUTE** — run the tool (e.g., `curate_wiki`, `wiki_write`)
4. **UPDATE_STATE** — record results, update subject state, handle errors

The watchdog component now uses a **2-stage stall abort**: if a tool execution stalls, the watchdog first attempts a soft timeout, then escalates to a hard abort. Ticket deduplication and max-seq IDs prevent duplicate alerts, and secret redaction ensures credentials never leak into logs or tickets.

### Compute Allocation

Wiki curation is a heavy multi-file reasoning task, so it runs on `agx-orin` (the most capable node). Lighter nodes like `orin-nano` and `z170n` (8K context window) are reserved for simpler queries. The system prompt enforces this by instructing the LLM to keep prompts lean on smaller-context nodes and reserve complex synthesis for `agx-orin`.

### RAG Search Behavior

When verified lessons match a query, `rag_search` is kept inline rather than deferred, ensuring the LLM has immediate access to relevant context during page synthesis.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **RAG** | Retrieval-Augmented Generation | The core pattern: the LLM retrieves relevant documents from a vector store before generating wiki content, grounding its output in real lab data |
| **LLM** | Large Language Model | The AI engine (running locally) that synthesizes wiki pages from prompts and retrieved context |
| **CRUD** | Create, Read, Update, Delete | The four basic operations `wiki_manage.py` exposes for page lifecycle management |
| **KV-cache** | Key-Value Cache | Caches attention keys/values during LLM inference to speed up repeated token generation across turns |
| **TTL** | Time to Live | How long a cached or queued item remains valid; relevant to curation state tracking and pending-subject expiry |
| **IaC** | Infrastructure as Code | The philosophy behind this entire system — wiki content is version-controlled in Git and deployed via automated pipelines, not manual edits |
| **AST** | Abstract Syntax Tree | Used by `grep_repo` and code-aware tools to parse Python files structurally rather than as plain text

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 08:53 AM EST.*
