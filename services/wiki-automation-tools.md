# Wiki Automation & Curation Tools

## Overview

The Wiki Automation & Curation Tools are a suite of Python-based utilities that keep the homelab's internal wiki (OtterWiki) continuously up to date. Rather than requiring manual documentation effort, these tools inspect recent Git commits across the lab's infrastructure repositories, pull relevant context from a RAG (Retrieval-Augmented Generation) knowledge base, and then use an LLM — prompted as "Raphael, sole author of wiki.home" — to synthesize or update wiki pages automatically. The system runs on the `agx-orin` machine and supports both one-shot manual steps and a background curation loop that works through subjects one at a time.

Recent development has focused on three areas: a **4-zone KV cache architecture** with thread lifecycle management and a context-aware `create_tool` gate in the orchestrator, **error-recovery hardening** in the harness (capping consecutive tool parse/lint errors at 2 retries), and **centralized linting** in `_wiki_guard` with a max 4-column mobile table linter.

---

## What Is Installed / Configured

| Component | Location | Purpose |
|---|---|---|
| `curate_wiki.py` | `lab-runner/tools/curate_wiki.py` | Main entry point; orchestrates all curation actions |
| `_wiki_planner.py` | `lab-runner/tools/_wiki_planner.py` | Builds LLM prompts, detects Git changes, synthesizes content |
| `_wiki_architect.py` | `lab-runner/tools/_wiki_architect.py` | Loads subject manifest, optimizes wiki taxonomy |
| `wiki_manage.py` | `lab-runner/tools/wiki_manage.py` | Low-level wiki CRUD (create, read, delete pages) |
| `wiki_read.py` | `lab-runner/tools/wiki_read.py` | Reads existing wiki page content |
| `wiki_write.py` | `lab-runner/tools/wiki_write.py` | Publishes new or updated wiki page content |
| `wiki_search.py` | `lab-runner/tools/wiki_search.py` | Searches for relevant documentation (planned: semantic vector retrieval) |
| `_wiki_guard.py` | `lab-runner/tools/_wiki_guard.py` | Centralized path/Markdown linting, error recovery, mobile table enforcement |

---

## What Each Component Does

### Orchestrator (`curate_wiki.py`)

The top-level entry point. It coordinates the full curation pipeline: detecting what changed, planning what to write, and dispatching writes. Recent commits added a **4-zone KV cache architecture** with thread lifecycle management and a **context-aware `create_tool` gate** — meaning the orchestrator now decides whether a new tool definition should be created based on accumulated context rather than always creating one.

### Planner (`_wiki_planner.py`)

Inspects recent Git commits across infrastructure repos, builds structured LLM prompts with relevant RAG context, and synthesizes draft wiki content. This is the "brain" that decides what a page should say.

### Architect (`_wiki_architect.py`)

Manages the wiki's taxonomy — loading the subject manifest and optimizing how pages are organized. Ensures new content fits into the existing structure rather than creating orphan pages.

### Guard (`_wiki_guard.py`)

Centralizes all linting and validation. Enforces:

- Max 4-column mobile table rule (prevents unreadable tables on phones)
- Path and Markdown syntax validation
- Defensive tool JSON/Markdown parsing with error recovery
- Consecutive error cap (2 retries max before aborting)

### Wiki CRUD Tools (`wiki_manage.py`, `wiki_read.py`, `wiki_write.py`)

Low-level operations against OtterWiki. `wiki_write` publishes content; `wiki_read` retrieves existing pages; `wiki_manage` handles create/delete operations.

### Search (`wiki_search.py`)

Currently provides keyword/regex matching. Per the Semantic Vector RAG Upgrade Plan, this is slated to be upgraded to semantic vector retrieval using embeddings served from `z170n` (`192.168.1.103`) with a sqlite-vec database on `sandbox` (`192.168.1.99`).

---

## How It Is Deployed & Wired Together

### Execution Flow

1. **Trigger** — A background curation loop or manual invocation calls `curate_wiki.py`
2. **Detect** — `_wiki_planner.py` scans Git history for recent changes
3. **Context** — RAG knowledge base is queried for relevant existing documentation
4. **Synthesize** — LLM (Qwen2.5-Coder-14B on `z170n`) generates draft content
5. **Lint** — `_wiki_guard.py` validates output (table columns, Markdown syntax, JSON structure)
6. **Publish** — `wiki_write.py` commits the page to OtterWiki's Git-backed repository

### Planned Semantic RAG Architecture

| Node | Role |
|---|---|
| `z170n` (`192.168.1.103`) | Embedding model server (nomic-embed-text or bge-small-en-v1.5) via `llama-server` |
| `sandbox` (`192.168.1.99`) | sqlite-vec vector store in `/opt/otterwiki/app-data/` |

- **Auto-Sync:** A Git post-commit hook in `/opt/otterwiki/app-data/repository` triggers a Python re-indexer whenever pages are edited via the OtterWiki UI or `wiki_write`
- **Deployment:** Codified in Maynard2000/homelab-iac via Ansible playbooks

### Error Recovery (Recent Hardening)

The harness now caps consecutive tool parse/lint errors at **2 retries**. If `_wiki_guard` detects malformed JSON or invalid Markdown from the LLM output, it attempts recovery twice before escalating — preventing infinite retry loops that would stall the curation pipeline.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 03:55 PM EST.*
