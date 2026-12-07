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
| `config.py` | `lab-runner/tools/config.py` | Holds SSH connection details (`SSH_KEY_PATH`, `SSH_USER`, `WIKI_HOST`) |

The tool is registered under the name `curate_wiki` and accepts a JSON argument object with an `action` field and an optional `subject` slug.

---

## What Each Service / Component Does

### `curate_wiki.py` — The Orchestrator

This is the brain of the operation. It accepts six actions:

- **`status`** — Reports the current state of background curation (paused or running, last curated timestamps).
- **`step`** — Performs a single curation pass: picks the next subject that has unmatched Git changes, reads the existing wiki page (if any), synthesizes new Markdown content via the LLM, and publishes it.
- **`reorganize`** — Calls `optimize_taxonomy` to restructure the wiki's subject hierarchy when the infrastructure has evolved enough that the old categorization no longer fits.
- **`pause` / `resume`** — Toggles the background curation loop on or off. When paused, no automatic steps run. When resumed, curation yields automatically when the user is chatting.
- **`prune`** — Deletes legacy or orphan pages from the wiki that are no longer listed in the subject manifest (except `home.md`, which is always preserved).

A threading lock (`_WORK_LOCK`) ensures only one curation step or reorganization runs at a time, preventing race conditions.

### `_wiki_planner.py` — Prompt Construction & Synthesis

This module does the heavy lifting of content generation. It:

1. **Detects Git changes** via `git_changed_files` and `git_head`, scanning the infrastructure-as-code directory (`IAC_DIR`) and the runner directory (`RUNNER_DIR`).
2. **Builds a system prompt** that instructs the LLM to act as "Raphael, sole author of wiki.home" and produce a 600–1100 word educational deep-dive covering what is installed, what each component does, and how everything is wired together — strictly grounded in the provided RAG snippets and Git files.
3. **Assembles the user prompt** from four context blocks: the page title, a diff note summarizing recent Git changes, the existing wiki page content (truncated to 2500 characters), RAG knowledge hits, and canonical Git file contents.
4. **Calls `synthesize_subject`** which sends the assembled prompt to the LLM and returns the generated Markdown.

### `_wiki_architect.py` — Taxonomy Management

Provides `load_manifest` to read the current subject manifest (a list of subjects with slugs, titles, and watch patterns) and `optimize_taxonomy` to restructure the wiki's categorization when the infrastructure has grown or changed significantly.

### `wiki_manage.py`, `wiki_read.py`, `wiki_write.py` — Wiki CRUD Layer

These three modules handle direct interaction with the OtterWiki instance over SSH (using credentials from `config.py`). `wiki_read_run` fetches existing page content, `wiki_write_run` publishes or updates pages, and `wiki_manage_run` handles deletions. The write module appends a curation footer with timestamp and provenance.

---

## How It Is Deployed and Wired Together

### Data Flow

```
Git Repos (IAC_DIR, RUNNER_DIR)
        │
        ▼
  git_changed_files() ──► pending file list
        │
        ▼
  _pick_next_subject() ──► matches pending files to subject "watch" patterns
        │
        ▼
  wiki_read_run() ──► existing page content (via SSH to WIKI_HOST)
        │
        ▼
  synthesize_subject() ──► LLM call with system + user prompt
        │
        ▼
  wiki_write_run() ──► publishes updated page (via SSH to WIKI_HOST)
        │
        ▼
  _save_state() ──► persists last_curated timestamps & remaining pending files
```

### State Management

The orchestrator maintains a persistent state dictionary (`st`) that tracks:

- **`paused`** — boolean flag for the background loop.
- **`last_curated`** — a dict mapping each subject slug to the UTC timestamp of its last curation.
- **`pending_files`** — the list of Git-changed files that have not yet been incorporated into a wiki page.

After each successful curation step, the state is saved, the home page is updated via `_update_home`, and the pending file list is pruned of files that were consumed.

### Concurrency & Safety

A `_WORK_LOCK` (threading lock) prevents overlapping curation steps. If a step is already running when a new one is requested, the tool returns immediately with a "busy" message rather than blocking. The `reorganize` action also acquires this lock, ensuring taxonomy changes don't collide with content synthesis.

### Pruning Logic

The `prune` action lists all remote wiki pages, compares them against the allowed set (current subject slugs plus `home.md`), and deletes any orphan pages via `wiki_manage_run(action="delete")`. This keeps the wiki clean as subjects are retired or renamed.

### Connection Details

All wiki interactions go over SSH to the host defined by `WIKI_HOST` in `config.py`, authenticated with the key at `SSH_KEY_PATH` as user `SSH_USER`. The wiki repository path is defined as `WIKI_REPO` in `wiki_manage.py`.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 03:23 PM EST.*
