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
| `sync_rag.py` | `lab-runner/tools/` | Syncs wiki content into the Qdrant vector store |
| `capability_gate.py` | `lab-runner/` | Routes user intents to the correct tool; classifies mutating vs. read-only |

---

## What Each Service Does in Plain English

### `curate_wiki.py` — The Orchestrator

This is the top-level tool. When the LLM (Raphael) is asked to "curate the wiki" or discover new subjects, it calls `curate_wiki` with `{"action": "curate"}`. This triggers the full pipeline: subject discovery, page synthesis (including the Learning Corner / TLA glossary), homepage (`home.md`) updates, and RAG re-indexing. It also tracks per-slug state — recording timestamps of last successful curation (`_curated`) and clearing stale error flags.

### `_wiki_planner.py` — The Prompt Builder

Inspects recent Git commits across infrastructure repos, pulls relevant RAG context, and constructs the LLM prompt that instructs Raphael to write or update a wiki page. It enforces the grounding constraint: only facts present in the provided RAG snippets and canonical Git files may appear in the output.

### `_wiki_architect.py` — The Taxonomy Manager

Loads the subject manifest (a structured list of wiki topics) and optimizes the wiki's taxonomy — deciding which pages exist, how they relate, and whether new subjects need to be created or old ones merged.

### `wiki_manage.py` / `wiki_write.py` — CRUD & Publishing

`wiki_manage.py` provides low-level create, read, and delete operations on OtterWiki pages. `wiki_write.py` handles publishing — taking synthesized Markdown from the planner and committing it to the OtterWiki repository.

### `wiki_search.py` — Keyword Lookup

Allows the LLM (or a user) to search existing OtterWiki pages by keyword, enabling inline retrieval during conversations when verified lessons match.

### `sync_rag.py` — Vector Store Sync

On every commit to OtterWiki, this tool syncs the updated content into **Qdrant** (the vector database). It also propagates deleted document paths so that stale embeddings are removed — preventing the LLM from retrieving outdated information.

### `capability_gate.py` — Intent Router & Safety Gate

This module classifies incoming user requests into intents (e.g., `ACTION_AVAILABLE`) and matches them to registered tools. Critically, it distinguishes **mutating tools** (those that change state: `wiki_write`, `wiki_manage`, `restart_service`, `update_topology_cfg`, `create_tool`, `save_skill`, `reset_sandbox`) from read-only tools (`read_file`, `repo_map`, `grep_repo`, `search_output`, `find_tool`). This classification feeds into the TOOL SAFETY INVARIANT, ensuring the harness never executes a mutating action without proper validation.

---

## How It Is Deployed & Wired Together

### The 4-Phase State Machine

The harness that drives these tools was recently refactored into an explicit four-phase state machine:

1. **PLAN** — The LLM decides which tool(s) to call based on user intent.
2. **VALIDATE** — `capability_gate.py` checks whether the requested tools are mutating. If so, additional safety checks fire (the TOOL SAFETY INVARIANT, synced with `harness_policy.MUTATING_TOOLS`).
3. **EXECUTE** — The matched tools run (e.g., `curate_wiki`, `wiki_write`, `sync_rag`).
4. **UPDATE_STATE** — Results are recorded: per-slug timestamps, error flags cleared, RAG re-indexed.

### Data Flow

```
Git commits → _wiki_planner.py (detect changes)
            → RAG context retrieval (Qdrant)
            → LLM synthesis (Raphael persona)
            → wiki_write.py (publish to OtterWiki)
            → sync_rag.py (update Qdrant embeddings)
            → home.md (update homepage topology)
```

### Watchdog & Ticket Engine (Hardened)

Recent commits added:

- **2-stage stall abort**: If a curation run stalls, the watchdog first attempts a soft retry, then force-aborts after a second timeout.
- **Ticket dedup**: Duplicate tickets are suppressed using max-sequence IDs, preventing redundant alerts.
- **Secret redaction**: Any secrets that leak into logs or ticket bodies are automatically redacted before storage.

### Compute Constraints

The system respects token economy rules: `orin-nano` and `z170n` nodes have 8K context windows, so heavy multi-file reasoning is reserved for `agx-orin`. Files are sliced (`repo_map` / `grep_repo`) before reading to keep prompts lean.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **RAG** | Retrieval-Augmented Generation | The wiki tools pull context from a RAG pipeline (Qdrant vector DB) so the LLM writes grounded, fact-based pages rather than hallucinating. |
| **LLM** | Large Language Model | The AI (Raphael) that synthesizes wiki content from prompts + RAG context. |
| **CRUD** | Create, Read, Update, Delete | The four basic operations `wiki_manage.py` exposes for page lifecycle management. |
| **CI/CD** | Continuous Integration / Continuous Deployment | The commit-triggered sync (`sync_rag` on every commit) is a mini CI/CD pipeline for documentation. |
| **KV-cache** | Key-Value Cache | Relevant to the 8K context constraint on smaller nodes; caching strategy affects how much RAG context fits in a prompt. |
| **TTL** | Time To Live | Used in ticket/watchdog logic to determine when stale entries expire. |
| **OOM** | Out of Memory | A risk when running large LLM inference on constrained nodes; the compute slicing rules mitigate this. |
| **State Machine** | Finite State Machine | The harness's 4-phase design (PLAN→VALIDATE→EXECUTE→UPDATE_STATE) ensures no tool executes without passing safety validation. |
| **Vector DB** | Vector Database

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 05:07 AM EST.*
