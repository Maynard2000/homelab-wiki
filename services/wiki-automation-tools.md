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
| `sync_rag.py` | `lab-runner/` | Indexes wiki + repo content into Qdrant vector DB |
| `capability_gate.py` | `lab-runner/` | Routes user intents to the correct tool; enforces safety |

---

## What Each Service / Component Does

### `curate_wiki.py` — The Orchestrator

This is the top-level entry point. When the LLM receives a request like *"curate the wiki"*, the capability gate routes it here with `{"action": "curate"}`. The script then:

1. **Discovers subjects** — scans Git history across infrastructure repos for recent commits.
2. **Synthesizes pages** — builds prompts for the LLM, which generates or updates wiki pages complete with a Learning Corner / TLA glossary.
3. **Updates `home.md`** — refreshes the wiki homepage to reflect new or changed pages.
4. **Re-indexes RAG** — triggers `sync_rag` so the vector database stays current.

It also tracks per-subject state (last curated timestamp, pending status, last error) so the background loop can work through subjects methodically without re-processing the same topic.

### `_wiki_planner.py` — Prompt Builder & Change Detector

This module inspects recent Git commits, diffs, and file changes to determine *what* needs updating. It constructs the LLM prompt with relevant context — including RAG search results — so the model has enough grounding to write accurate pages.

### `_wiki_architect.py` — Taxonomy Manager

Loads the subject manifest (the list of all wiki topics) and helps optimize the wiki's structure — deciding which pages exist, how they're organized, and whether new subjects need to be created.

### `wiki_manage.py` & `wiki_write.py` — CRUD & Publishing

`wiki_manage.py` handles low-level operations: creating, reading, and deleting wiki pages on disk. `wiki_write.py` takes synthesized content and publishes it — writing the Markdown file and ensuring it lands in the correct OtterWiki directory.

### `wiki_search.py` — Keyword Lookup

Provides keyword-based search across existing OtterWiki pages, used both by the curation pipeline (to check for existing coverage) and by the LLM during conversation.

### `sync_rag.py` — Vector Index Sync

After any wiki change, this script re-indexes content into **Qdrant**, the homelab's vector database. Recent commits added two important behaviors:

- **Deleted-document path propagation**: when a wiki page is deleted, its path is sent to `sync_rag` so the stale vector entry is removed from Qdrant.
- **OtterWiki inclusion**: OtterWiki is now explicitly included in every `sync_rag` run, ensuring the LLM always has fresh wiki context.

### `capability_gate.py` — Intent Router & Safety Enforcer

This module sits between the user (or LLM) and the tool registry. It:

- Matches user intent to available tools via regex on the input text.
- Classifies tools as **mutating** (write operations like `wiki_write`, `wiki_manage`, `restart_service`) vs. read-only (`read_file`, `repo_map`, `grep_repo`).
- Enforces the **TOOL SAFETY INVARIANT** — the set of mutating tools is kept in sync with `harness_policy.MUTATING_TOOLS` so no unauthorized write operations slip through.

---

## How It Is Deployed & Wired Together

### Data Flow

```
Git Commits → _wiki_planner.py (detect changes)
            → sync_rag.py (pull context from Qdrant)
            → LLM (synthesize page via Raphael prompt)
            → wiki_write.py (publish to OtterWiki)
            → sync_rag.py (re-index into Qdrant)
```

### The 4-Phase Harness State Machine

Recent refactoring extracted the curation logic into an explicit state machine:

1. **PLAN** — Determine what needs curation (which subjects, which pages).
2. **VALIDATE** — Check safety invariants, confirm mutating tools are authorized.
3. **EXECUTE** — Run the actual wiki synthesis and write operations.
4. **UPDATE_STATE** — Record timestamps, clear errors, mark subjects as curated.

This separation makes the system more robust — a failure in EXECUTE won't leave state inconsistent because UPDATE_STATE only runs after successful completion.

### Watchdog & Ticket Hardening

The watchdog monitors for stalled curation runs. Recent hardening added:

- **2-stage stall abort**: a soft warning first, then a hard kill if the process remains stuck.
- **Ticket dedup**: prevents duplicate tickets from being filed for the same issue.
- **Max-seq IDs**: ensures ticket IDs are monotonically increasing.
- **Secret redaction**: strips credentials and tokens from any logged output or ticket content.

### RAG Integration

The `rag_search` function is kept inline when verified lessons match, avoiding unnecessary round-trips. The `sync_rag` pipeline runs on every commit to OtterWiki, ensuring the vector store never drifts from the canonical wiki content.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Full Name | Why It Matters Here |
|---|---|---|
| **RAG** | Retrieval-Augmented Generation | The curation tools pull context from a RAG index (Qdrant) so the LLM writes grounded, accurate wiki pages instead of hallucinating. |
| **LLM** | Large Language Model | The engine that synthesizes wiki content from prompts + RAG context. |
| **CRUD** | Create, Read, Update, Delete | The four basic operations `wiki_manage.py` supports for page lifecycle management. |
| **Git** | Git (version control) | The source of truth for change detection — commits trigger curation. |
| **KV** | Key-Value | Used in state tracking (slug → timestamp mappings) within `curate_wiki.py`. |
| **TTL** | Time-To-Live | Relevant to cache/state expiry in the curation loop's pending-subject tracking. |
| **ID** | Identifier | Ticket IDs use max-seq to guarantee uniqueness and ordering. |
| **API** | Application Programming Interface

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 05:39 PM EST.*
