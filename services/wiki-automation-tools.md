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
| `wiki_search.py` | `lab-runner/tools/` | Searches OtterWiki pages by keyword or semantic query |
| `sync_rag.py` | `lab-runner/tools/` | Syncs wiki pages into the Qdrant vector store |
| `capability_gate.py` | `lab-runner/` | Intent classifier; gates tool calls by safety policy |

---

## What Each Service Does (Plain English)

### `curate_wiki.py` — The Orchestrator

This is the brain of the curation pipeline. When invoked with `{"action": "curate"}`, it:

1. Runs **subject discovery** — scanning Git history across all infrastructure repos to find topics that have changed or lack wiki coverage.
2. **Synthesizes pages** using the LLM, ensuring every page includes a Learning Corner / TLA glossary.
3. **Updates `home.md`** — the wiki homepage — to reflect new or revised subjects.
4. **Re-indexes RAG** so the freshly written content is immediately searchable.

It also tracks per-slug state (last curated timestamp, pending errors) so the background loop can resume where it left off.

### `_wiki_planner.py` — Prompt Builder & Change Detector

Inspects recent Git commits, diffs, and file changes to build context-rich LLM prompts. It decides *what* needs updating and *what source material* to feed the model.

### `_wiki_architect.py` — Taxonomy Manager

Loads the subject manifest (the canonical list of wiki topics) and optimizes the wiki's structure — ensuring pages are well-organized, non-redundant, and properly categorized.

### `wiki_write.py` & `wiki_manage.py` — Page CRUD

`wiki_write.py` publishes new or updated pages to OtterWiki. `wiki_manage.py` provides lower-level create, read, and delete operations. Both are registered as **mutating tools** in the capability gate, meaning they require explicit intent matching before execution.

### `sync_rag.py` — Vector Store Sync

On every commit, this tool syncs OtterWiki pages into **Qdrant** (the vector database). Critically, it now also sends **deleted document paths** during incremental sync, ensuring stale embeddings are purged and the RAG index stays clean.

### `capability_gate.py` — Safety Gate

Classifies user intent and matches it against the tool registry. It distinguishes between **read-only tools** (`read_file`, `repo_map`, `grep_repo`, `search_output`) and **mutating tools** (`wiki_write`, `wiki_manage`, `restart_service`, `update_topology_cfg`, `create_tool`, `save_skill`, `reset_sandbox`). The TOOL SAFETY INVARIANT ensures that mutating tools are only invoked when the intent classifier explicitly matches them — never as a side effect of a read-only request.

---

## How It's Wired Together

### The Curation Flow

```
Git Commits → _wiki_planner.py (detect changes)
            → _wiki_architect.py (taxonomy check)
            → LLM synthesis (Raphael persona)
            → wiki_write.py (publish to OtterWiki)
            → sync_rag.py (index into Qdrant)
            → curate_wiki.py (update state, re-index)
```

### The 4-Phase Harness State Machine

The harness that drives tool execution has been refactored into four explicit phases:

1. **PLAN** — Determine which tools to invoke based on user intent.
2. **VALIDATE** — Check the plan against `harness_policy.MUTATING_TOOLS` and the TOOL SAFETY INVARIANT.
3. **EXECUTE** — Run the approved tool calls.
4. **UPDATE_STATE** — Record results, update tracking state, handle errors.

This separation ensures that no mutating action can bypass validation.

### Watchdog & Ticket Hardening

The watchdog now uses a **2-stage stall abort**: if a curation task stalls, it first attempts a soft retry, then escalates to a hard abort. The ticket engine deduplicates tickets (preventing duplicate alerts for the same issue), uses **max-seq IDs** (monotonically increasing identifiers to prevent collisions), and applies **secret redaction** to ensure no credentials leak into ticket text or wiki pages.

### RAG Sync Details

- `sync_rag` runs on every commit to OtterWiki.
- It performs **incremental sync** — only changed or new documents are re-embedded.
- Deleted document paths are now propagated, so Qdrant removes orphaned vectors.
- The `rag_search` function stays inline when verified lessons match, avoiding unnecessary re-synthesis.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Full Name | Why It Matters Here |
|---|---|---|
| **RAG** | Retrieval-Augmented Generation | The core pattern: the LLM retrieves relevant wiki/docs from a vector store before generating, grounding its output in real lab data |
| **LLM** | Large Language Model | The AI model (running on `agx-orin`) that synthesizes wiki pages from prompts and context |
| **CRUD** | Create, Read, Update, Delete | The four basic operations `wiki_manage.py` provides for page lifecycle management |
| **CI/CD** | Continuous Integration / Continuous Deployment | The commit-triggered sync pipeline is a form of CI — every Git push triggers RAG re-indexing |
| **KV-cache** | Key-Value Cache | In LLM inference, caching attention keys/values across tokens; relevant because `agx-orin` handles heavy multi-file reasoning while smaller nodes (`orin-nano`, `z170n`) are limited to 8K context |
| **TTL** | Time To Live | Used in caching and state tracking; the curation state tracks timestamps per slug to know when a page was last curated |
| **OOM** | Out of Memory | A critical failure mode; the 2-stage stall abort helps prevent OOM conditions by killing stuck processes before they exhaust RAM |
| **IaC** | Infrastructure as Code | The entire homelab (including wiki automation) is defined in Git repos, making it reproducible and auditable |
| **PXE** | Preboot Execution Environment | Network boot protocol; relevant to how lab nodes are provisioned and why infrastructure repos track hardware configs |
| **AST** | Abstract Syntax

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 01:53 PM EST.*
