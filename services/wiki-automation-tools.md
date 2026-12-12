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
| `sync_rag.py` | `lab-runner/tools/` | Indexes wiki pages into Qdrant; propagates deletions |
| `capability_gate.py` | `lab-runner/` | Classifies user intent; gates mutating vs. read-only tools |
| `harness_policy.py` | `lab-runner/` | Defines `MUTATING_TOOLS` list for safety invariants |

---

## What Each Service / Component Does

### `curate_wiki.py` — The Orchestrator

This is the top-level entry point. When invoked with `{"action": "curate"}`, it:

1. Runs **subject discovery** — scanning Git repos for recent commits and identifying which wiki subjects need attention.
2. **Synthesizes pages** using the LLM with a mandatory Learning Corner / TLA glossary section.
3. **Updates `home.md`** — the wiki homepage topology.
4. **Re-indexes RAG** so the new content is immediately searchable.

It also tracks per-subject state (timestamps, pending flags, error history) so the curation loop can resume or retry without duplicating work.

### `_wiki_planner.py` — Prompt Builder & Git Diff Detector

Builds the LLM prompt by:
- Detecting recent Git changes across infrastructure repos
- Pulling relevant RAG context (canonical git files, system prompts)
- Injecting the "Raphael" persona instructions and formatting rules

### `_wiki_architect.py` — Taxonomy Manager

Loads the subject manifest and optimizes the wiki's page structure — deciding which subjects exist, how they're organized, and whether new pages should be created or existing ones merged.

### `wiki_write.py` / `wiki_manage.py` — CRUD Layer

- `wiki_write.py` publishes new or updated Markdown pages to OtterWiki.
- `wiki_manage.py` handles create, read, delete operations at a low level.

### `sync_rag.py` — Vector Index Sync

On every commit, this tool:
- Indexes OtterWiki pages into **Qdrant** (vector database)
- Sends **deleted document paths** so stale vectors are pruned
- Ensures the RAG knowledge base stays in sync with the wiki's current state

### `capability_gate.py` — Safety Gate

Classifies incoming user intent into categories like `ACTION_AVAILABLE`. It distinguishes between **mutating tools** (e.g., `wiki_write`, `restart_service`, `create_tool`) and **read-only tools** (e.g., `read_file`, `repo_map`, `grep_repo`). This prevents accidental destructive operations.

### `harness_policy.py` — Mutating Tools Registry

Defines the canonical `MUTATING_TOOLS` list. The recent commit `f29edaa` synced the TOOL SAFETY INVARIANT prompt with this list, ensuring the LLM's self-policing rules match the actual code-level gate.

---

## How It Is Deployed & Wired Together

### Execution Flow

```
User/Watchdog triggers curate_wiki
        │
        ▼
  capability_gate.py classifies intent
        │
        ▼
  curate_wiki.py orchestrates:
    1. _wiki_architect.py → subject manifest
    2. _wiki_planner.py → LLM prompt + Git diff
    3. LLM call (agx-orin local model)
    4. wiki_write.py → publish to OtterWiki
    5. sync_rag.py → index into Qdrant
```

### Key Integration Points

- **Git hooks / commit triggers**: Every commit to OtterWiki fires `sync_rag.py` to keep Qdrant vectors current. Deleted pages propagate their paths so stale embeddings are removed.
- **Harness 4-phase state machine**: The refactored harness (`3b90bcc`) processes curation actions through PLAN → VALIDATE → EXECUTE → UPDATE_STATE, ensuring each step is validated before execution.
- **Watchdog hardening** (`dac8ccd`): The watchdog now uses a 2-stage stall abort (warn then kill), ticket deduplication to avoid duplicate alerts, max-seq IDs for ordering, and secret redaction to prevent credential leakage in logs.
- **Inline RAG search** (`c3af6f0`): When verified lessons match, `rag_search` runs inline rather than requiring a separate round-trip, reducing latency.

### Token Economy & Model Routing

Per `SYSTEM_PROMPT.md`, the system respects compute constraints:
- `orin-nano` and `z170n` have **8K context** — prompts are kept lean
- `agx-orin` handles heavy multi-file reasoning (wiki synthesis, complex curation)
- Files are sliced via `repo_map` / `grep_repo` before reading to minimize token usage

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **RAG** | Retrieval-Augmented Generation | The wiki tools pull context from a RAG index (Qdrant) so the LLM has grounding facts before writing pages |
| **LLM** | Large Language Model | The synthesis engine that writes wiki pages from prompts + context |
| **CRUD** | Create, Read, Update, Delete | The basic operations `wiki_manage.py` exposes for page lifecycle |
| **Git** | Git version control | Source of truth for infrastructure changes; triggers curation and RAG sync |
| **CI** | Continuous Integration | The commit-triggered automation pattern (sync_rag on every commit) |
| **API** | Application Programming Interface | The tool registry and capability gate expose structured interfaces |
| **ID** | Identifier | Max-seq IDs ensure tickets and pages have deterministic ordering |
| **KV** | Key-Value | The per-subject state tracking uses key-value pairs (slug → timestamp) |
| **TTL** | Time To Live | Stale state entries and RAG vectors are pruned to prevent drift |
| **ORM** | Object-Relational Mapping | Not used here, but the CRUD layer is the wiki's equivalent abstraction |
| **TLA** | Three-Letter Acronym | The Learning Corner requirement ensures every page defines its j

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 12:38 PM EST.*
