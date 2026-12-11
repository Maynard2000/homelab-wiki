# Wiki Automation & Curation Tools

## Overview

The Wiki Automation & Curation Tools are a suite of Python-based utilities that keep the homelab's internal wiki (OtterWiki) continuously up to date. Rather than requiring manual documentation effort, these tools inspect recent Git commits across the lab's infrastructure repositories, pull relevant context from a RAG (Retrieval-Augmented Generation) knowledge base, and then use an LLM — prompted as "Raphael, sole author of wiki.home" — to synthesize or update wiki pages automatically. The system runs on the `agx-orin` machine and supports both one-shot manual steps and a background curation loop that works through subjects one at a time.

Recent development has focused on four areas: **syncing the TOOL SAFETY INVARIANT with `harness_policy.MUTATING_TOOLS`**, **hardening the watchdog and ticket engine with 2-stage stall abort, ticket dedup, max-seq IDs, and secret redaction**, **refactoring the harness into a 4-phase state machine (PLAN → VALIDATE → EXECUTE → UPDATE_STATE)**, and **wiring OtterWiki into `sync_rag` with deleted-document path propagation on every commit**.

---

## What Is Installed / Configured

| Component | Location | Purpose |
|---|---|---|
| `curate_wiki.py` | `lab-runner/tools/` | Main entry point; orchestrates all curation actions |
| `_wiki_planner.py` | `lab-runner/tools/` | Builds LLM prompts, detects Git changes, synthesizes content |
| `_wiki_architect.py` | `lab-runner/tools/` | Loads subject manifest, optimizes wiki taxonomy |
| `wiki_manage.py` | `lab-runner/tools/` | Low-level wiki CRUD (create, read, delete pages) |
| `wiki_write.py` | `lab-runner/tools/` | Publishes new or updated wiki pages to OtterWiki |
| `wiki_search.py` | `lab-runner/tools/` | Searches OtterWiki pages by keyword or semantic query |
| `sync_rag.py` | `lab-runner/` | Syncs wiki pages into the Qdrant vector store |
| `capability_gate.py` | `lab-runner/` | Classifies user intent and gates tool access |
| `harness_policy.py` | `lab-runner/` | Defines `MUTATING_TOOLS` list for safety enforcement |

---

## What Each Service / Component Does

### `curate_wiki.py` — The Orchestrator

This is the top-level entry point. When invoked with `{"action": "curate"}`, it:

1. Runs **subject discovery** — scanning Git repos for new or changed infrastructure.
2. **Synthesizes pages** using the LLM, ensuring every page includes a Learning Corner / TLA glossary.
3. **Updates `home.md`** — the wiki homepage topology.
4. **Re-indexes RAG** so the new content is immediately searchable.

It also tracks per-slug curation state (timestamps, error history, pending flags) so the background loop can resume where it left off.

### `_wiki_planner.py` — Prompt Builder & Git Diff Detector

Inspects recent commits across infrastructure repos, extracts relevant diffs, and constructs the LLM prompt that includes the persona instruction ("Raphael, sole author of wiki.home"), the existing wiki page content, and the RAG knowledge hits. This is where the system decides *what* to write and *how* to frame it.

### `_wiki_architect.py` — Taxonomy Manager

Loads the subject manifest (the canonical list of wiki topics) and optimizes the wiki's structure — deciding which pages exist, how they're organized, and whether new subjects need to be created.

### `wiki_manage.py` & `wiki_write.py` — CRUD & Publishing

`wiki_manage.py` provides low-level create/read/delete operations on OtterWiki pages. `wiki_write.py` handles publishing — taking synthesized Markdown content and committing it to the OtterWiki repository.

### `sync_rag.py` — Vector Store Sync

On every commit to OtterWiki, this script syncs the wiki content into **Qdrant** (the vector database). Recent changes added:

- **Deleted-document path propagation** — when a page is removed, its path is sent to Qdrant so stale vectors are purged.
- **Incremental sync** — only changed pages are re-embedded, not the entire wiki.

### `capability_gate.py` — Intent Classification & Tool Gating

This module classifies incoming user requests into intents (e.g., `ACTION_AVAILABLE`) and determines which tools are needed. It distinguishes between **read-only tools** (`read_file`, `repo_map`, `grep_repo`, `search_output`, `find_tool`) and **mutating tools** (`wiki_write`, `wiki_manage`, `restart_service`, `update_topology_cfg`, `create_tool`, `save_skill`, `reset_sandbox`). If a request involves code or file operations, it automatically includes code-reading tools alongside the matched tools.

### `harness_policy.py` — Safety Invariant

Defines the canonical `MUTATING_TOOLS` list. The TOOL SAFETY INVARIANT ensures that any tool classified as mutating is properly gated — the harness will not execute destructive operations without explicit intent matching.

---

## How It Is Deployed & Wired Together

### The 4-Phase Harness State Machine

The harness (the execution engine that runs tools) was recently refactored into four explicit phases:

1. **PLAN** — Determine what action to take based on user intent and context.
2. **VALIDATE** — Check the plan against safety policies (is this a mutating tool? Is it allowed?).
3. **EXECUTE** — Run the tool(s) in sequence.
4. **UPDATE_STATE** — Record results, update curation state, persist any changes.

This separation ensures that validation happens *before* execution, preventing accidental mutations.

### Data Flow

```
Git Commits → _wiki_planner.py (detect changes)
    → RAG search (Qdrant) for context
    → LLM synthesis (on agx-orin)
    → wiki_write.py (publish to OtterWiki)
    → sync_rag.py (re-index in Qdrant)
```

### Watchdog & Ticket Engine Hardening

The watchdog monitors for stalled curation runs. Recent hardening added:

- **2-stage stall abort** — a soft warning first, then a hard abort if the stall persists.
- **Ticket dedup** — prevents duplicate tickets for the same issue.
- **Max-seq IDs** — ensures ticket IDs don't collide.
- **Secret redaction** — strips credentials from any logged output or ticket content.

### Compute & Token Economy

The system is mindful of context window limits across nodes:

- `orin-nano` and `z170n` have **8K context** — prompts must be lean.
- `agx-orin` handles heavy multi-file reasoning and LLM synthesis.
- Files are sliced via `repo_map` / `grep_repo` before reading to minimize token usage.

### Integration Points

- **`rag_search`** is kept inline when verified lessons match, avoiding unnecessary round-trips.
- **`update_topology_cfg`** is available for adjusting node service tracking, role badges, and alert thresholds (`ram_pct`, `disk_pct`, `temp_c`, `load_1m`, `gpu_pct`, `vram_pct`).
- The curation loop runs as a background process, working through subjects one at a time to avoid overwhelming the LLM or the vector store.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **RAG** | Retrieval-Augmented Generation | The wiki curation system pulls context from a RAG knowledge base before synthesizing pages, ensuring factual grounding |
| **LLM** | Large Language Model | The synthesis engine that writes wiki pages; runs on `agx-orin` |
| **CRUD** | Create, Read, Update, Delete | The basic operations `wiki_manage.py` provides for page lifecycle |
| **CI/CD** | Continuous Integration / Continuous Deployment | Git commits trigger `sync_rag`, making this a CI-like pipeline

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 10:05 AM EST.*
