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
- **`prune`** — Deletes legacy or orphan wiki pages that no longer correspond to any subject in the manifest (except `home.md`, which is always preserved).

A threading lock (`_WORK_LOCK`) ensures only one curation step runs at a time. If a step is already in progress, subsequent requests are rejected with a "busy" message.

### `_wiki_planner.py` — Prompt Construction & Synthesis

This module is responsible for the LLM interaction. It:

1. **Detects Git changes** via `git_changed_files` and `git_head`, comparing the current HEAD against previously recorded state to identify which files have been modified.
2. **Builds a system prompt** that instructs the LLM to act as "Raphael, sole author of wiki.home" and produce an educational deep-dive covering what is installed, what each component does, and how everything is wired together — strictly grounded in the provided RAG snippets and Git files.
3. **Assembles the user prompt** by concatenating: the page title, a diff note summarizing recent Git changes, the existing wiki page content (truncated to 2,500 characters), RAG knowledge hits, canonical Git file contents, and any extra context.
4. **Calls `synthesize_subject`** which sends the assembled prompt to the LLM and returns the generated Markdown.

The module also exports `IAC_DIR` and `RUNNER_DIR` constants that define the paths to the infrastructure-as-code and runner repositories used for change detection.

### `_wiki_architect.py` — Taxonomy Management

This module handles the structural organization of the wiki:

- **`load_manifest`** — Reads the subject manifest (a list of subjects, each with a `slug`, `title`, and `watch` list of file patterns).
- **`optimize_taxonomy`** — Restructures the subject hierarchy when the infrastructure has evolved. This is called automatically during a `step` action if unmatched pending files exist, or manually via the `reorganize` action.

### `wiki_manage.py`, `wiki_read.py`, `wiki_write.py` — Wiki CRUD Layer

These three modules provide the low-level interface to OtterWiki:

- `wiki_read_run(page=...)` fetches the current Markdown content of a page.
- `wiki_write_run(page=..., content=...)` publishes or updates a page and returns a confirmation string starting with "Published".
- `wiki_manage_run(action="delete", src=...)` removes a page and returns a confirmation starting with "Deleted".

The `WIKI_REPO` constant in `wiki_manage.py` defines the repository path for wiki content.

### `config.py` — Connection Configuration

A minimal module that exports three constants: `SSH_KEY_PATH`, `SSH_USER`, and `WIKI_HOST`. These are used by the wiki CRUD modules to establish SSH connections to the wiki host.

---

## How It Is Deployed and Wired Together

### Execution Flow (Step Action)

1. **Lock acquisition** — `_WORK_LOCK.acquire(blocking=False)` prevents concurrent runs.
2. **Taxonomy check** — If no explicit subject is given and there are unmatched pending files, `optimize_taxonomy` is called to restructure subjects, then `load_manifest` refreshes the subject list.
3. **Subject selection** — `_pick_next_subject` chooses the next subject whose `watch` patterns match files in the pending changes list.
4. **Read existing content** — `wiki_read_run` fetches the current page; if it doesn't exist, an empty string is used.
5. **Match changes** — Pending files are filtered to only those matching the subject's `watch` patterns.
6. **Synthesize** — `synthesize_subject` builds the LLM prompt (system + user) and generates new Markdown.
7. **Publish** — A timestamp footer is appended (`*Curated by Raphael (agx-orin) from Git + RAG on <timestamp>.*`), then `wiki_write_run` publishes the page.
8. **State update** — The `last_curated` dictionary in the state file is updated with the new timestamp, processed files are removed from `pending_files`, and the home page is refreshed via `_update_home`.
9. **Lock release** — The lock is released in a `finally` block.

### State Persistence

Curation state (paused flag, last curated timestamps, pending files) is persisted via `_save_state` and `_load_state` functions, allowing the background loop to resume across restarts.

### Data Flow Summary

```
Git Repos (IAC_DIR, RUNNER_DIR)
        │
        ▼
  git_changed_files() ──► pending file list
        │
        ▼
  _pick_next_subject() ──► target subject + matched changes
        │
        ▼
  wiki_read_run() ──► existing Markdown
        │
        ▼
  synthesize_subject() ──► LLM prompt (system + user) ──► new Markdown
        │
        ▼
  wiki_write_run() ──► OtterWiki (via SSH to WIKI_HOST)
        │
        ▼
  _update_home() ──► home.md refreshed
```

### Prune Action

The `prune` action lists all remote pages via `_list_remote_pages`, compares them against the allowed set (all subject slugs plus `home.md`), and deletes any orphans using `wiki_manage_run(action="delete")`.

### Reorganize Action

The `reorganize` action acquires the work lock, calls `optimize_taxonomy` to restructure the subject manifest based on current infrastructure, reloads the manifest, and saves state — ensuring the wiki's categorization stays aligned with the actual lab topology.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 06:11 AM EST.*
