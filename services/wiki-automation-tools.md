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
| `wiki_search.py` | `lab-runner/tools/wiki_search.py` | Searches for relevant documentation and runbook context |
| `_wiki_guard.py` | `lab-runner/tools/_wiki_guard.py` | Centralized path/markdown linting and error recovery |

---

## What Each Service Does

### `curate_wiki.py` — Orchestrator

The top-level driver. It accepts a subject (or iterates through a manifest), detects recent Git changes in the relevant infrastructure repos, assembles context via RAG, and hands everything to the planner for LLM synthesis. Recent commits added a **4-zone KV cache architecture** with thread lifecycle management and a context-aware `create_tool` gate, meaning the orchestrator now decides intelligently when to invoke downstream tools rather than firing them unconditionally.

### `_wiki_planner.py` — Prompt Builder & Synthesizer

Constructs the LLM prompt by combining:
- Recent commit diffs from infrastructure repos
- RAG-retrieved context chunks from the vector store
- The existing wiki page (if updating)

The LLM (served on `z170n` at `192.168.1.103`) generates the page content. Recent commits added **mode-aware Auto routing** and dedicated **Profile/Machines tabs**, allowing the planner to select different synthesis strategies depending on the page type.

### `_wiki_architect.py` — Taxonomy Manager

Loads the subject manifest and optimizes the wiki's page structure — deciding which pages should exist, how they relate, and what topics they cover.

### `wiki_write.py` — Publisher

Writes the synthesized Markdown to OtterWiki's Git-backed repository at `/opt/otterwiki/app-data/repository`. After a successful write, a **Git post-commit hook** triggers a Python re-indexer that chunks the new page and updates the vector store.

### `wiki_search.py` — Context Retriever

Upgraded from exact keyword/regex matching to **semantic vector retrieval**. It embeds the query via `z170n` (`192.168.1.103`) and returns the top 3–5 matching Markdown chunks from the vector store on `sandbox` (`192.168.1.99`). This allows Raphael to find relevant runbooks by concept without filling the 24,576-token context window.

### `_wiki_guard.py` — Linting & Error Recovery

Centralizes all path validation and Markdown linting. Enforces a **max 4-column mobile table linter** to keep wiki pages readable on phones. Handles error recovery with a cap of 2 consecutive retries before escalating.

---

## How It Is Wired Together

### Key Nodes

| Node | IP | Role |
|---|---|---|
| `agx-orin` | — | Runs lab-runner tools (curate_wiki, planner, guard) |
| `z170n` | `192.168.1.103` | LLM inference (Qwen2.5-Coder-14B) + embedding model |
| `sandbox` | `192.168.1.99` | Vector store (sqlite-vec) + OtterWiki repository |

### Data Flow

1. **Trigger** — `curate_wiki.py` runs manually or on a schedule, targeting a subject.
2. **Change Detection** — `_wiki_planner.py` inspects recent Git commits in infrastructure repos.
3. **Context Retrieval** — `wiki_search.py` embeds the query via `z170n` and retrieves top chunks from the sqlite-vec database on `sandbox` (`192.168.1.99`).
4. **Synthesis** — The planner sends the assembled prompt to the LLM on `z170n` (`192.168.1.103`), which generates Markdown.
5. **Linting** — `_wiki_guard.py` validates the output (table columns, paths, formatting). Up to 2 retries on lint failures.
6. **Publish** — `wiki_write.py` commits the page to `/opt/otterwiki/app-data/repository`.
7. **Re-index** — A Git post-commit hook fires a Python re-indexer that chunks the new page and updates the sqlite-vec embeddings on `sandbox`.

### Vector Store Architecture

- **Engine:** sqlite-vec (single-file, zero external daemons)
- **Location:** `/opt/otterwiki/app-data/` on `sandbox` (`192.168.1.99`)
- **Embedding Model:** Served on `z170n` (`192.168.1.103`) via `llama-server` or a dedicated systemd service (e.g., nomic-embed-text or bge-small-en-v1.5)
- **Statelessness:** `ai-master` remains completely stateless; all state lives in the single sqlite-vec file

### Deployment

All infrastructure — the embedding service, indexer script, and Git post-commit hook — is codified in **Maynard2000/homelab-iac** via Ansible playbooks before being applied to the target nodes.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 11:10 PM EST.*
