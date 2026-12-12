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
| `sync_rag` | `lab-runner/` | Re-indexes OtterWiki pages into the Qdrant vector store |
| `capability_gate.py` | `lab-runner/` | Routes user intent to the correct tool; enforces safety |

---

## What Each Service / Component Does

### `curate_wiki.py` — The Orchestrator

This is the top-level entry point. When invoked with `{"action": "curate"}`, it:

1. Runs **subject discovery** — scanning Git history across infrastructure repos to find topics that have changed or lack wiki coverage.
2. **Synthesizes pages** using the LLM, ensuring every page includes a Learning Corner / TLA glossary.
3. **Updates `home.md`** — the wiki homepage — to reflect new or revised pages.
4. **Re-indexes RAG** so the new content is immediately searchable.

It also tracks per-subject state (last curated timestamp, pending status, last error) so the curation loop can resume intelligently if interrupted.

### `_wiki_planner.py` — Prompt Builder & Change Detector

Inspects recent Git commits, diffs, and file paths to determine *what* changed and *which* wiki pages need updating. It constructs the LLM prompt with relevant context pulled from the RAG knowledge base, keeping prompts lean for smaller-context models.

### `_wiki_architect.py` — Taxonomy Manager

Loads the subject manifest (a structured list of wiki topics) and optimizes the wiki's taxonomy — deciding which pages exist, how they're organized, and whether new subjects warrant new pages.

### `wiki_manage.py` & `wiki_write.py` — CRUD & Publishing

`wiki_manage.py` provides low-level create, read, and delete operations on wiki pages. `wiki_write.py` handles publishing — taking synthesized Markdown content and writing it to the OtterWiki repository, triggering downstream sync.

### `sync_rag` — Vector Store Synchronization

On every commit to OtterWiki, `sync_rag` re-indexes all wiki pages into **Qdrant** (the vector database). Recent commits added:

- **Deleted-document path propagation**: when a page is removed, its path is sent to Qdrant so stale embeddings are purged.
- **Incremental sync**: only changed documents are re-embedded, keeping sync fast.

### `capability_gate.py` — Intent Router & Safety Enforcer

This module parses user requests and matches them to registered tools. It classifies intent as `ACTION_AVAILABLE` and identifies which tools are **mutating** (write operations like `wiki_write`, `wiki_manage`, `restart_service`, `update_topology_cfg`, `create_tool`, `save_skill`, `reset_sandbox`) versus read-only (`read_file`, `repo_map`, `grep_repo`, `search_output`, `find_tool`). The TOOL SAFETY INVARIANT ensures mutating tools are only invoked when explicitly matched and validated.

---

## How It Is Deployed & Wired Together

### Execution Flow

```
User request ("curate the wiki")
  → capability_gate.py (intent match → curate_wiki)
    → curate_wiki.py (orchestrator)
      → _wiki_architect.py (subject manifest / taxonomy)
      → _wiki_planner.py (Git diff detection + RAG context pull)
        → sync_rag (fetches relevant embeddings from Qdrant)
      → LLM synthesis (Raphael persona, 600-1100 word pages)
      → wiki_write.py (publish to OtterWiki repo)
      → sync_rag (re-index new/changed pages into Qdrant)
```

### The 4-Phase Harness State Machine

The harness that drives tool execution follows a strict state machine:

1. **PLAN** — Determine what action to take based on user intent.
2. **VALIDATE** — Check the plan against `harness_policy.MUTATING_TOOLS` and safety invariants.
3. **EXECUTE** — Run the matched tool(s).
4. **UPDATE_STATE** — Record results, update subject state, handle errors.

This refactoring (commit `3b90bcc`) ensures no mutating action fires without passing validation.

### Watchdog & Ticket Engine Hardening

The watchdog monitors for stalled curation runs. Recent hardening added:

- **2-stage stall abort**: first attempt retries; second triggers abort and ticket creation.
- **Ticket dedup**: prevents duplicate tickets for the same failure.
- **Max-seq IDs**: sequential ticket IDs with a ceiling to prevent overflow.
- **Secret redaction**: ensures no credentials leak into ticket text or logs.

### Data Flow Summary

- **Git repos** → commit history → `_wiki_planner.py` detects changes
- **Qdrant** (vector DB) → RAG embeddings → context for LLM prompts
- **OtterWiki** (Git-backed Markdown repo) → source of truth for published pages
- **`sync_rag`** → bidirectional sync: OtterWiki commits trigger Qdrant re-indexing; deleted pages propagate removals

### Compute & Token Economy

Per the system prompt, prompts are kept lean for nodes with 8K context (`orin-nano`, `z170n`), while heavy multi-file reasoning is reserved for `agx-orin`. Files are sliced via `repo_map` / `grep_repo` before reading to minimize token usage.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **RAG** | Retrieval-Augmented Generation | The wiki curation system pulls context from a RAG index (Qdrant) so the LLM has accurate, up-to-date knowledge when synthesizing pages. |
| **LLM** | Large Language Model | The engine that writes wiki pages — prompted as "Raphael" with structured instructions. |
| **CRUD** | Create, Read, Update, Delete | The four basic operations `wiki_manage.py` exposes for page lifecycle management. |
| **KV-cache** | Key-Value Cache | Caches attention key/value pairs during LLM inference to speed up repeated prompts within a session. |
| **TTL** | Time To Live | Used in caching and state

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 01:18 AM EST.*
