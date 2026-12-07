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
- **`prune`** — Removes legacy or orphan pages from the wiki that no longer correspond to any subject in the manifest (except `home.md`, which is always preserved).

A threading lock (`_WORK_LOCK`) prevents concurrent curation steps from colliding. If a step is already running, subsequent requests are rejected with a "busy" message.

### `_wiki_planner.py` — Prompt Construction & Synthesis

This module does the heavy lifting of content generation. It:

1. **Detects Git changes** via `git_changed_files` and `git_head`, comparing the current HEAD against previously recorded state.
2. **Builds a system prompt** that instructs the LLM to act as "Raphael, sole author of wiki.home" and produce a 600–1100 word Markdown deep-dive covering what is installed, what each component does, and how it is wired together — strictly grounded in the provided RAG snippets and Git files.
3. **Assembles the user prompt** with four context blocks: the page title, recent Git change notes, the existing wiki page content (truncated to 2500 characters), and RAG knowledge hits plus canonical Git file contents.
4. **Calls `synthesize_subject`** which sends the assembled prompt to the LLM and returns the generated Markdown.

It also exports `IAC_DIR` and `RUNNER_DIR` path constants used to locate the relevant Git repositories.

### `_wiki_architect.py` — Taxonomy Management

Provides two key functions:

- **`load_manifest`** — Reads the subject manifest (a list of wiki subjects, each with a `slug`, `title`, and `watch` list of file patterns).
- **`optimize_taxonomy`** — Restructures the subject hierarchy when the infrastructure has grown or changed significantly, ensuring the wiki's categorization stays aligned with reality.

### `wiki_manage.py`, `wiki_read.py`, `wiki_write.py` — Wiki I/O

These three modules handle the actual read/write operations against the OtterWiki instance:

- `wiki_read_run(page=...)` fetches existing page content (returns `"Page not found"` if the page doesn't exist yet).
- `wiki_write_run(page=..., content=...)` publishes or updates a page (returns `"Published..."` on success).
- `wiki_manage_run(action="delete", src=...)` deletes orphan pages during prune operations.

All three connect to the wiki host using the SSH credentials defined in `config.py`.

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
  _pick_next_subject() ──► target subject (slug + watch patterns)
        │
        ▼
  wiki_read_run() ──► existing Markdown (or empty string)
        │
        ▼
  synthesize_subject(target, existing, matched_changes)
        │  ┌─────────────────────────────────┐
        │  │ System prompt: "You are Raphael"│
        │  │ User prompt: title + diff +     │
        │  │ existing page + RAG hits +      │
        │  │ canonical Git files             │
        │  └─────────────────────────────────┘
        ▼
  wiki_write_run() ──► published page + footer timestamp
        │
        ▼
  _save_state() ──► updates last_curated timestamp,
                     removes curated files from pending
        │
        ▼
  _update_home() ──► refreshes the wiki home page index
```

### State Management

The tool maintains a persistent state dictionary (saved via `_save_state`) that tracks:

- **`paused`** — Boolean flag for the background loop.
- **`last_curated`** — A dict mapping each subject slug to its last curation timestamp (UTC).
- **`pending_files`** — The list of Git-changed files not yet consumed by any curation step.

### Concurrency Control

A `threading.Lock` (`_WORK_LOCK`) ensures only one curation step or reorganize operation runs at a time. Both the `step` and `reorganize` actions acquire this lock non-blockingly; if it's already held, the action returns immediately with a "busy" message rather than queuing.

### Pruning Logic

During a `prune` action, the tool lists all remote wiki pages via `_list_remote_pages()`, compares them against the allowed set (all manifest subject slugs plus `home.md`), and deletes any page not in that set using `wiki_manage_run(action="delete")`.

### Footer & Attribution

Every curated page receives a footer appended by the orchestrator:

```markdown
---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2025-01-15 14:30 UTC.*
```

This provides clear provenance for each wiki page's content and timestamp.

---

## Summary Table

| Action | What Happens | Key Modules Involved |
|---|---|---|
| `step` | Pick next subject → read existing page → synthesize via LLM → publish → update state | `curate_wiki`, `_wiki_planner`, `wiki_read`, `wiki_write` |
| `reorganize` | Restructure subject taxonomy, reload manifest | `_wiki_architect`, `curate_wiki` |
| `prune` | Delete orphan pages not in manifest | `wiki_manage` |
| `pause` / `resume` | Toggle background loop flag in state | `curate_wiki` |
| `status` | Report paused state and last-curated timestamps | `curate_wiki` |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 12:44 PM EST.*
