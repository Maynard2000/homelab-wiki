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
| `sync_rag.py` | `lab-runner/tools/` | Syncs wiki content into Qdrant vector store |
| `capability_gate.py` | `lab-runner/` | Intent classifier; gates tool access by safety tier |

---

## What Each Service Does (Plain English)

### `curate_wiki.py` — The Orchestrator

This is the brain of the curation pipeline. When invoked with `{"action": "curate"}`, it:

1. Runs **subject discovery** — scanning Git history across all tracked repos to find infrastructure changes that haven't been documented yet.
2. Selects a target subject and its slug.
3. Delegates to `_wiki_planner.py` to build the LLM prompt and synthesize page content.
4. Calls `wiki_write` to publish the page to OtterWiki.
5. Updates `home.md` (the wiki homepage) with the new page link.
6. Re-indexes the RAG store so the new content is immediately searchable.

It also maintains a **state dictionary** per subject, tracking timestamps (`last_curated`), pending actions, and clearing `last_error` on success.

### `_wiki_planner.py` — Prompt Builder & Synthesizer

Inspects recent Git commits (via `git log`), diffs, and file changes. It assembles a structured prompt that includes:

- The existing wiki page (if updating)
- Relevant RAG context (canonical files, prior lessons)
- Instructions for the LLM persona (Raphael)

The LLM then generates or rewrites the page content, including the mandatory **Learning Corner / TLA glossary** section.

### `_wiki_architect.py` — Taxonomy Manager

Loads the **subject manifest** (a structured list of all wiki topics) and optimizes the wiki's organizational structure — deciding which pages exist, how they're grouped, and whether new subjects need to be created or old ones merged.

### `wiki_write.py` / `wiki_manage.py` — CRUD Layer

`wiki_manage.py` provides low-level operations: create, read, update, delete individual wiki pages on disk. `wiki_write.py` wraps this with publishing logic — writing the final Markdown file to the OtterWiki repository and committing it to Git.

### `wiki_search.py` — Keyword Search

Provides keyword-based search across OtterWiki pages, used both by the curation pipeline (to check for existing coverage) and by the LLM during conversation when it needs to look up documentation.

### `sync_rag.py` — Vector Store Sync

After any wiki commit, this tool:

- **Ingests** new or updated pages into **Qdrant** (the vector database)
- **Propagates deleted document paths** so stale embeddings are removed
- Runs on **every commit** to OtterWiki, ensuring the RAG index never drifts from the wiki

### `capability_gate.py` — Safety Gate

Classifies incoming user intent and determines which tools are available. It distinguishes between:

- **Read-only tools** (`read_file`, `repo_map`, `grep_repo`, `search_output`, `read_output`, `find_tool`)
- **Mutating tools** (`wiki_write`, `wiki_manage`, `restart_service`, `update_topology_cfg`, `create_tool`, `save_skill`, `reset_sandbox`)

The gate checks whether the user's request matches explicit tool names, infers whether code-level access is needed, and returns an intent classification (`ACTION_AVAILABLE`) with the matched tools and whether any are mutating. This is the enforcement layer for the **TOOL SAFETY INVARIANT**.

---

## How It's Wired Together

### Data Flow

```
Git Commits (all repos)
       │
       ▼
  curate_wiki.py ──► _wiki_architect.py (subject manifest)
       │
       ▼
  _wiki_planner.py ──► RAG context (Qdrant)
       │                    ▲
       ▼                    │
  LLM (agx-orin)     sync_rag.py
       │                    ▲
       ▼                    │
  wiki_write.py ──► OtterWiki (Git repo)
       │
       ▼
  home.md update
```

### The 4-Phase Harness State Machine

Recent refactoring extracted the harness into four explicit phases:

1. **PLAN** — Determine what action to take (which subject, which page)
2. **VALIDATE** — Check safety invariants, confirm tool permissions via `capability_gate.py`
3. **EXECUTE** — Run the actual tool (write page, sync RAG, etc.)
4. **UPDATE_STATE** — Record completion, update subject state dict, clear errors

This separation ensures that mutating operations are always gated and that state is only updated after successful execution.

### Watchdog & Ticket Engine Hardening

The watchdog monitors for stalled curation runs. Recent improvements:

- **2-stage stall abort**: First attempt graceful shutdown; if that fails, force-terminate
- **Ticket dedup**: Prevents duplicate tickets for the same issue
- **Max-seq IDs**: Ensures ticket IDs are monotonically increasing
- **Secret redaction**: Strips credentials from any logged output or ticket content

### RAG Sync on Every Commit

The `sync_rag` pipeline now includes OtterWiki as a source. On every commit to the wiki repo:

1. New/modified pages are chunked and embedded into Qdrant
2. Deleted document paths are sent to Qdrant for removal
3. The index stays consistent with the wiki without manual intervention

### Compute Constraints

The LLM inference runs on `agx-orin` (the most capable node). Lighter tasks may route to `orin-nano` or `z170n` (8K context window), but heavy multi-file curation reasoning is reserved for `agx-orin` to avoid context overflow.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **RAG** | Retrieval-Augmented Generation | The curation pipeline pulls context from a RAG store (Qdrant) so the LLM has accurate, current infrastructure knowledge when writing wiki pages |
| **LLM

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 09:32 PM EST.*
