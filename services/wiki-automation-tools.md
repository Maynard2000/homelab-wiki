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

---

## What Each Component Does (Plain English)

- **`curate_wiki.py`** — The orchestrator. It drives the full curation pipeline: detect what changed, plan what needs updating, invoke the LLM, and publish the result. Recent work added a **4-zone KV cache architecture**, **thread lifecycle management**, and a **context-aware `create_tool` gate** so the LLM only generates new tools when genuinely needed.

- **`_wiki_planner.py`** — Scans Git history for recent commits, assembles a prompt with relevant RAG context, and asks the LLM to draft or revise a wiki page. It decides *what* to write.

- **`_wiki_architect.py`** — Maintains the subject manifest (the taxonomy of all wiki pages). It ensures the wiki structure stays organized and identifies gaps.

- **`wiki_manage.py`** — Handles create, read, and delete operations against OtterWiki's underlying storage.

- **`wiki_read.py` / `wiki_write.py`** — Thin wrappers for reading and publishing page content. `wiki_write` commits changes to the OtterWiki Git repository at `/opt/otterwiki/app-data/repository`.

- **`wiki_search.py`** — Originally a keyword/regex search over SSH, now upgraded to **semantic vector retrieval**. It embeds the query via the embedding model on `z170n` (`192.168.1.103`) and returns the top 3–5 matching Markdown chunks from a **sqlite-vec** database on `sandbox` (`192.168.1.99`).

- **`_wiki_guard.py`** — Centralized linting layer. Enforces path validity, Markdown structure rules (including a **max 4-column mobile table linter**), and provides defensive tool JSON/Markdown parsing with error recovery. Recent commits capped consecutive tool parse/lint errors at **2 retries** to prevent runaway loops.

- **`config.py`** — Stores SSH credentials and host details so other tools can connect to the wiki server without hardcoding.

---

## How It Is Deployed and Wired Together

### Key Nodes

| Node | Role |
|---|---|
| `agx-orin` | Runs `lab-runner` (orchestrator + tools) |
| `z170n` (`192.168.1.103`) | Serves LLM inference (Qwen2.5-Coder-14B) and embedding model |
| `sandbox` (`192.168.1.99`) | Hosts OtterWiki and the sqlite-vec vector store |

### Data Flow

1. **Change Detection** — `curate_wiki.py` invokes `_wiki_planner.py`, which runs `git log` across infrastructure repos to find recent commits.

2. **Context Retrieval** — The planner calls `wiki_search.py`, which sends the query to the embedding model on `z170n` and queries the sqlite-vec index on `sandbox` to pull relevant Markdown chunks.

3. **LLM Synthesis** — The assembled prompt (Git diff + RAG context + existing page) is sent to Qwen2.5-Coder-14B on `z170n`. The 4-zone KV cache architecture manages context windows efficiently across multi-turn curation threads.

4. **Linting & Validation** — Before publishing, `_wiki_guard.py` validates the output: checks Markdown structure, enforces the 4-column table limit, and parses tool JSON. Up to 2 retries are allowed on parse/lint failures.

5. **Publishing** — `wiki_write.py` commits the final page to the OtterWiki Git repository at `/opt/otterwiki/app-data/repository` on `sandbox`.

6. **Auto-Sync** — A **Git post-commit hook** in the OtterWiki repository triggers a Python re-indexer that chunks the new/updated page and upserts embeddings into the sqlite-vec database, keeping search results fresh.

### Deployment Method

All infrastructure (embedding service, indexer script, Git hook, OtterWiki configuration) is codified in **Maynard2000/homelab-iac** via Ansible playbooks. The `lab-runner` tools themselves live in the lab-runner repository and are invoked directly on `agx-orin` — either manually or via a background curation loop that processes subjects sequentially.

### Verification

After any `wiki_write` succeeds, the standard verification step is to run `wiki_search` for a known term from the newly written page (e.g., `sqlite-vec`) to confirm the re-indexer hook fired and the content is retrievable.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 06:36 AM EST.*
