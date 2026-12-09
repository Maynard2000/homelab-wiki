# Wiki Automation & Curation Tools

## Overview

The Wiki Automation & Curation Tools are a suite of Python-based utilities that keep the homelab's internal wiki (OtterWiki) continuously up to date. Rather than requiring manual documentation effort, these tools inspect recent Git commits across the lab's infrastructure repositories, pull relevant context from a RAG (Retrieval-Augmented Generation) knowledge base, and then use an LLM — prompted as "Raphael, sole author of wiki.home" — to synthesize or update wiki pages automatically. The system runs on the `agx-orin` machine and supports both one-shot manual steps and a background curation loop that works through subjects one at a time.

---

## What Is Installed / Configured

| Component | Location | Purpose |
|---|---|---|
| `curate_wiki.py` | `lab-runner/tools/curate_wiki.py` | Main entry point; orchestrates all curation actions |
| `_wiki_planner.py` | `lab-runner/tools/_wiki_planner.py` | Builds LLM prompts, detects Git changes, synthesizes subject content |
| `_wiki_architect.py` | `lab-runner/tools/_wiki_architect.py` | Loads the subject manifest and optimizes wiki taxonomy |
| `wiki_manage.py` | `lab-runner/tools/wiki_manage.py` | Low-level wiki CRUD (create, read, delete pages) |
| `wiki_read.py` | `lab-runner/tools/wiki_read.py` | Reads existing wiki page content |
| `wiki_write.py` | `lab-runner/tools/wiki_write.py` | Publishes new or updated wiki page content |
| `wiki_search.py` | `lab-runner/tools/wiki_search.py` | Semantic vector search over wiki content |
| `config.py` | `lab-runner/tools/config.py` | Holds SSH connection details (`SSH_KEY_PATH`, `SSH_USER`, `WIKI_HOST`) |
| `_wiki_guard.py` | `lab-runner/tools/_wiki_guard.py` | Centralized path/Markdown linting and error recovery |

The tool is registered under the name `curate_wiki` and accepts a JSON argument object with an `action` field and an optional `subject` slug.

---

## What Each Service / Component Does

### `curate_wiki.py` — The Orchestrator

This is the top-level entry point. It implements a **4-zone KV cache architecture** with thread lifecycle management and a context-aware `create_tool` gate. When invoked, it:

- Detects recent Git changes across infrastructure repos
- Builds an LLM prompt via `_wiki_planner.py`
- Routes the synthesis output through `_wiki_guard.py` for linting
- Publishes results via `wiki_write.py`

The orchestrator also caps consecutive tool parse/lint errors at **2 retries** (via the harness) to prevent runaway loops.

### `_wiki_guard.py` — Linting & Error Recovery

A centralized module that enforces:

- **Max 4-column mobile table rule** — any table exceeding 4 columns is rejected
- Path validation and Markdown structural linting
- Defensive tool JSON/Markdown parsing with automatic error recovery

### `wiki_search.py` — Semantic Vector Search

Upgraded from exact keyword/regex matching to **semantic vector retrieval**. It embeds the query via the `z170n` node and returns the top 3–5 matching Markdown chunks from the vector store. This allows Raphael to find relevant runbooks by concept without filling the 24,576-token context window.

---

## How It Is Deployed & Wired Together

### Key Nodes

| Node | Role |
|---|---|
| `agx-orin` | Runs lab-runner and curation tools |
| `z170n` (`192.168.1.103`) | Embedding model server |
| `sandbox` (`192.168.1.99`) | Vector store & indexer host |

### Semantic Vector RAG Architecture

- **Embeddings (`z170n` — `192.168.1.103`):** Serves a lightweight embedding model (nomic-embed-text or bge-small-en-v1.5) via `llama-server` or a small systemd service using minimal VRAM alongside Qwen2.5-Coder-14B.
- **Vector Store & Indexer (`sandbox` — `192.168.1.99`):** Stores chunked Markdown embeddings in a single-file **sqlite-vec** database inside `/opt/otterwiki/app-data/` — zero external database daemons, keeping ai-master completely stateless.
- **Auto-Sync Hook:** A Git **post-commit hook** in `/opt/otterwiki/app-data/repository` triggers a Python re-indexer whenever pages are edited via the OtterWiki UI or `wiki_write`.

### Data Flow

1. Git commit detected → `curate_wiki.py` invoked
2. `_wiki_planner.py` builds prompt with RAG context from `wiki_search.py`
3. LLM (qwen2.5-coder-14b on `z170n`) synthesizes page content
4. `_wiki_guard.py` lints output (table columns, Markdown structure)
5. `wiki_write.py` publishes to OtterWiki
6. Post-commit hook re-indexes embeddings on `sandbox`

### Deployment

All infrastructure (embedding service, indexer script, Git hook) is codified in **Maynard2000/homelab-iac** via Ansible playbooks before applying.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 03:30 AM EST.*
