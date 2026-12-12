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
| `sync_rag.py` | `lab-runner/` | Re-indexes wiki pages into the Qdrant vector store |
| `capability_gate.py` | `lab-runner/` | Intent classifier; gates tool calls by safety tier |
| `harness_policy.py` | `lab-runner/` | Defines `MUTATING_TOOLS` safety invariant list |

---

## What Each Service / Component Does

### `curate_wiki.py` — The Orchestrator

This is the top-level entry point. When invoked with `{"action": "curate"}`, it:

1. Runs **subject discovery** — scanning Git history across infrastructure repos for undocumented changes.
2. **Synthesizes pages** using the LLM, ensuring every page includes a Learning Corner / TLA glossary.
3. **Updates `home.md`** — the wiki homepage index.
4. **Re-indexes RAG** so the new content is immediately searchable.

It also tracks per-subject state (timestamps, pending flags, last errors) so the curation loop can resume or retry without duplicating work.

### `_wiki_planner.py` — Prompt Builder & Git Diff Analyzer

This module constructs the LLM prompts. It inspects recent commits, extracts relevant diffs, and assembles context from the RAG knowledge base so the LLM has enough grounding to write accurate wiki content. It enforces the persona constraint ("Raphael, sole author of wiki.home") and the structural requirements (headings, tables, Learning Corner).

### `_wiki_architect.py` — Taxonomy Manager

Loads the subject manifest (the canonical list of wiki topics) and optimizes the wiki's taxonomy — deciding which subjects exist, how they're organized, and whether new subjects need to be created or old ones merged.

### `wiki_manage.py` / `wiki_write.py` / `wiki_search.py` — CRUD Layer

These three modules handle the mechanical operations:

- **`wiki_manage.py`**: Create, read, delete individual wiki pages.
- **`wiki_write.py`**: Publish new or updated pages to the OtterWiki repository.
- **`wiki_search.py`**: Keyword search across existing wiki pages.

### `sync_rag.py` — Vector Store Sync

On every commit to OtterWiki, this script syncs the wiki content into **Qdrant** (the vector database). Recent changes ensure that **deleted document paths are propagated** during incremental sync, preventing stale chunks from lingering in the index.

### `capability_gate.py` — Safety Gate

This module classifies incoming intents and determines which tools are available. It distinguishes between **read-only tools** (`read_file`, `repo_map`, `grep_repo`, `search_output`, `find_tool`) and **mutating tools** (`wiki_write`, `wiki_manage`, `restart_service`, `update_topology_cfg`, `create_tool`, `save_skill`, `reset_sandbox`). Mutating tools are gated behind the `MUTATING_TOOLS` invariant in `harness_policy.py`.

### `harness_policy.py` — Safety Invariant

Defines the canonical list of tools that modify state. The recent commit (`f29edaa`) synced the TOOL SAFETY INVARIANT prompt text with this authoritative list, ensuring the LLM never claims a tool is safe when it's actually mutating.

---

## How It Is Deployed & Wired Together

### Execution Flow

```
User/Agent request
  → capability_gate.py (intent classification)
    → curate_wiki.py (orchestration)
      → _wiki_architect.py (subject manifest)
      → _wiki_planner.py (prompt + Git diff)
      → LLM call (agx-orin local inference)
      → wiki_write.py (publish to OtterWiki)
      → sync_rag.py (re-index into Qdrant)
```

### Key Integration Points

- **Git hooks / commit triggers**: Every commit to OtterWiki fires `sync_rag.py`, which incrementally updates Qdrant. Deleted pages are explicitly propagated so the vector store stays consistent.
- **Harness state machine**: The 4-phase refactor (PLAN → VALIDATE → EXECUTE → UPDATE_STATE) governs how tool calls are sequenced. Curation actions go through VALIDATE before EXECUTE, preventing accidental mutations.
- **Watchdog & ticket engine**: The hardened watchdog uses a 2-stage stall abort — if a curation run stalls, it first retries, then aborts and files a ticket. Ticket dedup prevents duplicate alerts; max-seq IDs ensure monotonic ordering; secret redaction scrubs sensitive data from ticket bodies.
- **Token economy**: The system prompt instructs lean prompting for `orin-nano` and `z170n` (8K context windows), reserving heavy multi-file reasoning for `agx-orin` which has larger context capacity.

### Data Flow Summary

1. **Input**: Git commits across lab repos + RAG context from Qdrant.
2. **Processing**: LLM synthesizes wiki content with grounding constraints.
3. **Output**: Markdown pages written to OtterWiki; vectors synced to Qdrant.
4. **Feedback loop**: Updated RAG index feeds future curation runs, creating a self-improving documentation cycle.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **RAG** | Retrieval-Augmented Generation | The wiki tools pull context from a vector store before prompting the LLM, ensuring pages are grounded in real lab state rather than hallucinated. |
| **LLM** | Large Language Model | The synthesis engine that writes wiki pages; runs locally on `agx-orin`. |
| **CRUD** | Create, Read, Update, Delete | The four basic operations the wiki management layer supports. |
| **KV-cache** | Key-Value Cache | In LLM inference, caches attention keys/values across tokens; relevant to the 8K context constraints on smaller nodes. |
| **TTL** | Time To Live | Used in state tracking to expire stale curation entries and trigger re-evaluation. |
| **IaC** | Infrastructure as Code | The entire homelab (including wiki tooling) is version-controlled in Git, making all changes auditable

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 04:24 PM EST.*
