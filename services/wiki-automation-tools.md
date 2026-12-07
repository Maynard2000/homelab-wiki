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
- **`pause` / `resume`** — Toggles the background curation loop on or off. When paused, no automatic steps run. When resumed, curation yields automatically when the owner is chatting.
- **`prune`** — Deletes legacy or orphan pages from the remote wiki that no longer correspond to any subject in the current manifest (except `home.md`, which is always preserved).

A threading lock (`_WORK_LOCK`) ensures only one curation step or reorganization runs at a time. If a second request arrives while one is in progress, it is rejected with a "busy" message.

### `_wiki_planner.py` — Prompt Construction & Synthesis

This module does the heavy lifting of content generation. It:

1. **Detects Git changes** via `git_changed_files` and `git_head`, comparing the current HEAD against the last curated state.
2. **Builds a system prompt** that instructs the LLM to act as "Raphael, sole author of wiki.home" and produce a 600–1100 word Markdown deep-dive covering what is installed, what each component does, and how it is wired together — strictly grounded in the provided RAG snippets and Git files.
3. **Assembles the user prompt** with four context blocks: the page title, recent Git change notes, the existing wiki page content (truncated to 2500 characters), RAG knowledge hits, and canonical Git file contents.
4. **Calls `synthesize_subject`** which sends the assembled prompt to the LLM and returns the generated Markdown.

It also exports `IAC_DIR` and `RUNNER_DIR` constants that define the root paths of the infrastructure-as-code and lab-runner repositories, respectively.

### `_wiki_architect.py` — Taxonomy Management

This module provides two key functions:

- **`load_manifest`** — Reads the subject manifest (a structured list of wiki subjects, each with a `slug`, `title`, and `watch` list of file patterns).
- **`optimize_taxonomy`** — Restructures the subject hierarchy when the infrastructure has evolved. This is called automatically during a `step` action if unmatched pending files exist, or manually via the `reorganize` action.

### `wiki_read.py` / `wiki_write.py` / `wiki_manage.py` — Wiki I/O

These three modules handle all communication with the remote OtterWiki instance:

- **`wiki_read_run(page=...)`** — Fetches the current Markdown content of a wiki page. Returns `"Page not found"` if the page doesn't exist yet.
- **`wiki_write_run(page=..., content=...)`** — Publishes or updates a wiki page. Returns a string starting with `"Published"` on success.
- **`wiki_manage_run(action="delete", src=...)`** — Deletes a page from the remote wiki. Used by the `prune` action.

All three connect to the wiki host using SSH credentials defined in `config.py`.

---

## How It Is Deployed and Wired Together

### Data Flow (Single `step` Action)

```
Git Repos (IAC_DIR, RUNNER_DIR)
        │
        ▼
  git_changed_files() ──► pending file list
        │
        ▼
  _pick_next_subject() ──► matches pending files against
        │                   subject "watch" patterns
        ▼
  wiki_read_run() ──► existing page content (or "")
        │
        ▼
  synthesize_subject() ──► LLM call with system prompt
        │                    + RAG context + Git diffs
        ▼
  wiki_write_run() ──► publishes new Markdown + footer
        │
        ▼
  _save_state() ──► records last_curated timestamp,
        │            clears matched files from pending
        ▼
  _update_home() ──► refreshes the wiki home page
```

### State Management

The orchestrator maintains a persistent state dictionary (`st`) that tracks:

- **`paused`** — Boolean flag for the background loop.
- **`last_curated`** — A dictionary mapping each subject slug to its last curation timestamp (UTC).
- **`pending_files`** — A list of Git-changed files that haven't yet been incorporated into any wiki page.

State is persisted via `_save_state(st)` after every successful operation.

### Concurrency Control

A `threading.Lock` (`_WORK_LOCK`) prevents overlapping curation steps. Both the `step` and `reorganize` actions acquire this lock in non-blocking mode; if it's already held, the action returns immediately with a "busy" message.

### SSH Connectivity

All remote wiki operations (read, write, delete) go through SSH using the credentials in `config.py`:

| Config Variable | Purpose |
|---|---|
| `SSH_KEY_PATH` | Path to the private key used for authentication |
| `SSH_USER` | SSH username on the wiki host |
| `WIKI_HOST` | Hostname or IP of the OtterWiki server |

### Footer & Provenance

Every curated page is stamped with a footer:

```
---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2025-01-15 14:30 UTC.*
```

This provides clear provenance for each page and makes it easy to identify when content was last refreshed.

### Pruning Logic

The `prune` action compares all remote wiki pages against the set of allowed slugs (from the current manifest) plus `home.md`. Any page not in the allowed set is deleted, keeping the wiki clean of orphaned content from removed or renamed subjects.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 11:50 PM EST.*
