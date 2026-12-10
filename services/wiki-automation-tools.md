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
| `wiki_search.py` | `lab-runner/tools/wiki_search.py` | Searches for relevant documentation (keyword or semantic) |
| `_wiki_guard.py` | `lab-runner/tools/_wiki_guard.py` | Centralized path/Markdown linting, error recovery, mobile table enforcement |

---

## What Each Service Does in Plain English

### Core Curation Pipeline

- **`curate_wiki.py`** — The orchestrator. It decides *what* needs updating by scanning recent Git commits, then dispatches work to the planner and writer tools. It manages the background loop that processes one subject at a time.
- **`_wiki_planner.py`** — The brain. It constructs LLM prompts from Git diffs and RAG context, then synthesizes draft wiki content. It determines whether a page needs creation, update, or no action.
- **`_wiki_architect.py`** — The librarian. It loads a subject manifest and ensures the wiki taxonomy stays organized — deciding where new pages belong and flagging stale or orphaned pages.

### Wiki CRUD Tools

- **`wiki_read.py`** — Fetches the current Markdown content of an existing OtterWiki page so the planner can see what's already documented.
- **`wiki_write.py`** — Publishes new or updated Markdown content to OtterWiki. After a successful write, a Git post-commit hook triggers the re-indexer to keep the vector store in sync.
- **`wiki_manage.py`** — Handles page creation, deletion, and structural operations that go beyond simple read/write.

### Search & Retrieval

- **`wiki_search.py`** — Originally a keyword/regex search over SSH. The upgrade plan moves it to **semantic vector retrieval**: the query is embedded via `z170n` (`192.168.1.103`) and the top 3–5 matching Markdown chunks are returned from the sqlite-vec database on `sandbox` (`192.168.1.99`). This avoids filling the 24,576-token context window with raw page dumps.

### Guard & Linting

- **`_wiki_guard.py`** — Centralized validation layer. It enforces:
  - Path and Markdown linting rules
  - Defensive tool JSON/Markdown parsing with error recovery
  - **Max 4-column mobile table linter** — any table exceeding 4 columns is rejected
  - Consecutive tool parse/lint errors are capped at **2 retries** before the harness gives up on a tool call

---

## How It Is Deployed and Wired Together

### Infrastructure Nodes

| Node | Role |
|---|---|
| `agx-orin` | Runs the curation tools and LLM harness |
| `z170n` (`192.168.1.103`) | Embedding model server (nomic-embed-text or bge-small-en-v1.5) via `llama-server` |
| `sandbox` (`192.168.1.99`) | Hosts OtterWiki, sqlite-vec vector store, and the re-indexer |

### Data Flow

1. **Git change detection** — `curate_wiki.py` scans recent commits across infrastructure repos.
2. **Context retrieval** — `_wiki_planner.py` queries the RAG knowledge base (semantic vector search via `z170n` embeddings → sqlite-vec on `sandbox`) to pull relevant chunks.
3. **LLM synthesis** — The planner builds a prompt and sends it to the LLM (Qwen2.5-Coder-14B on `z170n`) using the 4-zone KV cache architecture for efficient context management.
4. **Tool gate** — The orchestrator's context-aware `create_tool` gate decides whether a new tool call is warranted or if existing data suffices.
5. **Lint & validate** — `_wiki_guard.py` validates the generated Markdown (table columns, paths, JSON structure). Up to 2 retries are allowed on parse/lint failures.
6. **Publish** — `wiki_write.py` commits the page to OtterWiki's Git repository at `/opt/otterwiki/app-data/repository`.
7. **Re-index** — A Git post-commit hook triggers the Python re-indexer, which chunks the new/updated page, embeds it via `z170n`, and upserts vectors into the sqlite-vec database.

### Deployment & Codification

The embedding service, indexer script, and Git post-commit hook are codified in **Maynard2000/homelab-iac** via Ansible playbooks before being applied to `sandbox`. This ensures the vector RAG pipeline is reproducible and version-controlled alongside the rest of the infrastructure.

### Recent Enhancements (from Git commits)

- **4-zone KV cache** — The orchestrator now partitions its KV cache into 4 zones with thread lifecycle management, improving context retention across multi-step curation sessions.
- **Error cap** — Harness caps consecutive tool parse/lint errors at 2 retries, preventing infinite loops on malformed LLM output.
- **Mobile table linter** — `_wiki_guard` enforces a hard 4-column maximum on all Markdown tables, ensuring wiki pages render cleanly on mobile devices.
- **Centralized linting** — Path and Markdown validation logic is consolidated into `_wiki_guard` rather than scattered across tools.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 07:03 PM EST.*
