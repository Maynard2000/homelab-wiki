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
| `wiki_search.py` | `lab-runner/tools/wiki_search.py` | Semantic vector search over wiki content |
| `config.py` | `lab-runner/tools/config.py` | SSH connection details (`SSH_KEY_PATH`, `SSH_USER`, `WIKI_HOST`) |
| `_wiki_guard.py` | `lab-runner/tools/_wiki_guard.py` | Centralized path/Markdown linting and error recovery |

---

## What Each Component Does

### Orchestrator (`curate_wiki.py`)

The main entry point. It coordinates the full curation pipeline: detecting what changed, planning what to write, and dispatching tools. Recent upgrades added a **4-zone KV cache architecture** that manages thread lifecycle and a **context-aware `create_tool` gate** — meaning the orchestrator now decides whether a new tool call is warranted based on accumulated context rather than firing unconditionally.

### Planner (`_wiki_planner.py`)

Builds the LLM prompt by inspecting recent Git commits across infrastructure repos, pulling in relevant RAG context, and framing the synthesis task. It detects which subjects have changed and determines what wiki pages need creation or updating.

### Architect (`_wiki_architect.py`)

Loads the subject manifest and optimizes the wiki taxonomy — deciding how pages should be organized, what subjects exist, and how they relate to each other.

### Guard (`_wiki_guard.py`)

Centralized linting and error recovery module. It enforces:

- **Path and Markdown linting** — validates page structure before publishing
- **Max 4-column mobile table enforcement** — rejects any table exceeding 4 columns to keep pages mobile-friendly
- **Defensive tool JSON/Markdown parsing** — handles malformed tool output gracefully
- **Error recovery** — works with the harness's 2-retry cap on consecutive tool parse/lint errors

### Wiki CRUD Tools

- **`wiki_read.py`** — Reads existing wiki page content from OtterWiki
- **`wiki_write.py`** — Publishes new or updated pages; triggers a Git post-commit hook that kicks off re-indexing
- **`wiki_manage.py`** — Low-level create, read, delete operations
- **`wiki_search.py`** — Semantic vector search; embeds queries via the embedding service on `z170n` (`192.168.1.103`) and returns top 3–5 matching Markdown chunks from the sqlite-vec store on `sandbox` (`192.168.1.99`)

---

## How It Is Deployed & Wired Together

### Key Nodes

| Node | Role |
|---|---|
| `agx-orin` | Runs the curation tools and LLM inference |
| `z170n` (`192.168.1.103`) | Embedding model server (e.g., nomic-embed-text) via `llama-server` |
| `sandbox` (`192.168.1.99`) | Vector store (sqlite-vec) and OtterWiki data |

### Data Flow

1. **Change Detection** — `curate_wiki.py` inspects recent Git commits across homelab repos
2. **Context Retrieval** — `_wiki_planner.py` queries the RAG knowledge base; `wiki_search.py` performs semantic vector search against the sqlite-vec database on `sandbox`
3. **Synthesis** — The LLM (Qwen2.5-Coder-14B on `z170n`) generates wiki content using the assembled prompt and context
4. **Linting** — `_wiki_guard.py` validates the output (table columns, Markdown structure, path correctness)
5. **Publishing** — `wiki_write.py` commits the page to OtterWiki's Git repository at `/opt/otterwiki/app-data/repository`
6. **Re-indexing** — A Git post-commit hook triggers a Python re-indexer that chunks and embeds the new page into the sqlite-vec database

### Deployment

All infrastructure components (embedding service, indexer script, Git hook) are codified in **Maynard2000/homelab-iac** via Ansible playbooks. The tools themselves live in `~/lab-runner/tools/` on `agx-orin` and connect to other nodes via SSH using credentials defined in `config.py`.

### Error Handling

The harness caps consecutive tool parse/lint errors at **2 retries** before aborting a tool call. Combined with `_wiki_guard`'s defensive parsing, this prevents runaway loops when the LLM produces malformed JSON or Markdown.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 12:49 PM EST.*
