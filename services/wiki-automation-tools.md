# Wiki Automation & Curation Tools

## Overview

The Wiki Automation & Curation Tools are a suite of Python-based utilities that keep the homelab's internal wiki (OtterWiki) continuously up to date. Rather than requiring manual documentation effort, these tools inspect recent Git commits across the lab's infrastructure repositories, pull relevant context from a RAG (Retrieval-Augmented Generation) knowledge base, and then use an LLM — prompted as "Raphael, sole author of wiki.home" — to synthesize or update wiki pages automatically. The system runs on the `agx-orin` machine and supports both one-shot manual steps and a background curation loop that works through subjects one at a time.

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

### Orchestration Layer

- **`curate_wiki.py`** — The top-level driver. It accepts a subject argument, invokes the planner to detect what changed, calls the LLM for synthesis, and then publishes the result via `wiki_write`. It also supports a background loop mode that iterates through a manifest of subjects.

- **`_wiki_planner.py`** — Detects recent Git commits across infrastructure repos, assembles a RAG context window from the knowledge base, and constructs the full LLM prompt (including the "Raphael" persona instructions). It handles the reasoning pass before any content is generated.

- **`_wiki_architect.py`** — Maintains the subject manifest (the taxonomy of wiki pages) and ensures new pages fit into the existing structure rather than creating duplicates or orphaned topics.

### Wiki CRUD Layer

- **`wiki_manage.py`** — Provides create, read, and delete operations against OtterWiki's Git-backed storage.
- **`wiki_read.py`** — Fetches the current Markdown content of a given wiki page.
- **`wiki_write.py`** — Commits new or updated Markdown content to the OtterWiki repository, triggering downstream re-indexing.

### Search & Retrieval

- **`wiki_search.py`** — Originally a keyword/regex matcher over SSH, now upgraded to semantic vector retrieval. It embeds the query via the embedding service on `z170n` (`192.168.1.103`) and returns the top 3–5 matching Markdown chunks from the sqlite-vec store on `sandbox` (`192.168.1.99`).

### Guardrails

- **`_wiki_guard.py`** — Centralizes all path validation, Markdown linting (including the max 4-column mobile table rule), and error recovery. It enforces defensive tool JSON/Markdown parsing and caps consecutive tool parse/lint errors at 2 retries before aborting.

---

## How It Is Deployed & Wired Together

### Node Roles

| Node | Role |
|---|---|
| `agx-orin` | Runs the curation tools and LLM harness |
| `z170n` (`192.168.1.103`) | Embedding model server (nomic-embed-text / bge-small-en-v1.5 via `llama-server`) |
| `sandbox` (`192.168.1.99`) | Vector store (sqlite-vec in `/opt/otterwiki/app-data/`) |

### Data Flow

1. **Commit detection** — `_wiki_planner.py` runs `git log` across infrastructure repos to identify changed files since the last curation pass.
2. **Context retrieval** — `wiki_search.py` sends the query to the embedding service on `z170n`, which returns a vector. That vector queries the sqlite-vec database on `sandbox` to retrieve relevant Markdown chunks.
3. **LLM synthesis** — The planner assembles the prompt (persona + Git diff + RAG chunks) and sends it to the reasoning model (Qwen2.5-Coder-14B on `z170n`).
4. **Guard validation** — `_wiki_guard.py` lints the generated Markdown: enforces ≤4-column tables, validates paths, and parses tool JSON defensively. Up to 2 retries are allowed on lint/parse failures.
5. **Publishing** — `wiki_write.py` commits the final Markdown to the OtterWiki Git repository at `/opt/otterwiki/app-data/repository`.
6. **Re-indexing** — A Git post-commit hook in that repository triggers a Python re-indexer that chunks the new page, embeds it via `z170n`, and upserts the vectors into sqlite-vec on `sandbox`.

### Deployment Method

All infrastructure (embedding service, indexer script, Git hook, sqlite-vec database) is codified in **Maynard2000/homelab-iac** via Ansible playbooks. The curation tools themselves live in `lab-runner/tools/` and are invoked directly on `agx-orin` — either manually or via the background loop.

### Recent Enhancements (from Git history)

- **4-zone KV cache architecture** added to the orchestrator with thread lifecycle management and a context-aware `create_tool` gate.
- **Consecutive error cap** — the harness now stops after 2 consecutive tool parse/lint errors to prevent runaway loops.
- **Mobile table linter** — `_wiki_guard` enforces a maximum of 4 columns per table to keep wiki pages mobile-friendly.
- **Centralized linting** — path and Markdown validation logic consolidated into `_wiki_guard` with unified error recovery.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 09:43 AM EST.*
