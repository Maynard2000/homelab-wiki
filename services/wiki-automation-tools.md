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
- **`prune`** — Deletes legacy or orphan pages from the wiki that no longer correspond to any subject in the manifest (except `home.md`, which is always preserved).

A threading lock (`_WORK_LOCK`) ensures only one curation step or reorganization runs at a time, preventing conflicting writes.

### `_wiki_planner.py` — Prompt Construction & Synthesis

This module does the heavy lifting of content generation. It:

1. **Detects Git changes** via `git_changed_files` and `git_head`, scanning the infrastructure-as-code directory (`IAC_DIR`) and the runner directory (`RUNNER_DIR`).
2. **Builds a system prompt** that instructs the LLM to act as "Raphael, sole author of wiki.home," producing an educational deep-dive (600–1100 words) grounded strictly in provided RAG snippets and Git files.
3. **Assembles a user prompt** containing the page title, a diff note summarizing recent changes, the existing wiki page content (truncated to 2500 characters), RAG knowledge hits, and canonical Git file contents.
4. **Calls `synthesize_subject`** which sends the assembled prompt to the LLM and returns the generated Markdown.

### `_wiki_architect.py` — Taxonomy Management

Provides `load_manifest` to read the subject manifest (a list of subjects with slugs, titles, and watch patterns) and `optimize_taxonomy` to restructure the wiki's categorization when the infrastructure has evolved. This is called automatically during a `step` if unmatched pending files exist, or manually via the `reorganize` action.

### `wiki_read.py` / `wiki_write.py` / `wiki_manage.py` — Wiki I/O

These three modules handle all read/write operations against the remote OtterWiki instance:

- `wiki_read_run(page=...)` fetches existing page content (returns `"Page not found"` if absent).
- `wiki_write_run(page=..., content=...)` publishes or updates a page, returning `"Published"` on success.
- `wiki_manage_run(action="delete", src=...)` deletes pages during pruning.

All three connect to the wiki host using SSH credentials from `config.py`.

---

## How It Is Deployed and Wired Together

### Data Flow (Single `step` Action)

```
Git repos (IAC_DIR, RUNNER_DIR)
        │
        ▼
  git_changed_files() ──► pending file list
        │
        ▼
  _pick_next_subject() ──► matches subject by "watch" patterns
        │
        ▼
  wiki_read_run() ──► existing page Markdown (or empty)
        │
        ▼
  synthesize_subject() ──► LLM call with system + user prompt
        │
        ▼
  wiki_write_run() ──► publishes updated page + curation footer
        │
        ▼
  _save_state() ──► records timestamp in last_curated dict
        │
        ▼
  _update_home() ──► refreshes the wiki home page index
```

### State Management

The tool maintains a persistent state dictionary (`st`) that tracks:

- **`paused`** — boolean flag for the background loop.
- **`last_curated`** — a dict mapping each subject slug to its last curation timestamp (UTC).
- **`pending_files`** — the list of Git-changed files not yet processed by any subject.

State is persisted via `_save_state(st)` after every successful operation.

### Concurrency & Safety

A `_WORK_LOCK` (threading lock) prevents overlapping curation steps. If a step or reorganize is already running, subsequent calls return immediately with a "busy" message rather than queuing.

### Curation Footer

Every published page receives an automatic footer:

```
---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2025-01-15 14:30 UTC.*
```

This provides provenance and timestamps for every wiki page.

### Pruning Logic

The `prune` action lists all remote pages, compares them against the allowed set (all manifest subject slugs plus `home.md`), and deletes any page not in that set. This keeps the wiki clean as subjects are retired or renamed.

### Configuration

Connection details live in `config.py`:

| Variable | Purpose |
|---|---|
| `SSH_KEY_PATH` | Path to the SSH private key for wiki host access |
| `SSH_USER` | Username for SSH connection |
| `WIKI_HOST` | Hostname/IP of the OtterWiki instance |

The tool runs entirely on `agx-orin` and communicates with the wiki over SSH, using the `wiki_manage.py` module's `WIKI_REPO` constant to identify the remote repository path.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 01:57 AM EST.*
