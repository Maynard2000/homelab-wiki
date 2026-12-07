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
- **`prune`** — Removes legacy or orphan pages from the wiki that no longer correspond to any subject in the manifest. It compares all remote pages against the allowed set of subject slugs (plus `home.md`) and deletes anything not in that set.

A threading lock (`_WORK_LOCK`) ensures only one curation step or reorganization runs at a time, preventing race conditions.

### `_wiki_planner.py` — Prompt Construction & Synthesis

This module does the heavy lifting of content generation. It:

1. **Detects Git changes** via `git_changed_files` and `git_head`, comparing the current state of infrastructure repos against what was last curated.
2. **Builds a system prompt** that instructs the LLM to act as "Raphael, sole author of wiki.home" and produce a structured educational deep-dive (600–1100 words, Markdown, with headings and tables).
3. **Assembles a user prompt** containing: the page title, a note about recent Git changes, the existing wiki page content (truncated to 2500 characters), RAG knowledge hits, and canonical Git file contents.
4. **Calls `synthesize_subject`** which sends the assembled prompt to the LLM and returns the generated Markdown.

The module also defines `IAC_DIR` and `RUNNER_DIR` — the local paths to the infrastructure-as-code and lab-runner repositories that are scanned for changes.

### `_wiki_architect.py` — Taxonomy Management

This module handles the structural organization of the wiki:

- **`load_manifest`** — Reads the subject manifest (a list of subjects, each with a `slug`, `title`, and `watch` patterns) that defines what pages should exist.
- **`optimize_taxonomy`** — Analyzes whether the current subject hierarchy still fits the infrastructure and restructures it if needed. This is called automatically during a `step` action if there are unmatched pending files, or manually via the `reorganize` action.

### `wiki_read.py` / `wiki_write.py` / `wiki_manage.py` — Wiki I/O

These three modules handle the actual reading and writing of wiki pages:

- **`wiki_read_run(page=...)`** — Fetches the current Markdown content of a wiki page. Returns `"Page not found"` if the page doesn't exist yet.
- **`wiki_write_run(page=..., content=...)`** — Publishes or updates a wiki page. Returns a string starting with `"Published"` on success.
- **`wiki_manage_run(action="delete", src=...)`** — Deletes a page from the wiki. Used by the `prune` action to clean up orphans.

All three communicate with the wiki host over SSH using the credentials defined in `config.py`.

---

## How It Is Deployed and Wired Together

### Data Flow (Single `step` Action)

```
┌─────────────────────────────────────────────────────────────────┐
│  curate_wiki.py  (action: "step")                               │
│                                                                 │
│  1. Acquire _WORK_LOCK                                          │
│  2. Check for unmatched pending files → maybe optimize_taxonomy │
│  3. _pick_next_subject(subjects, state, pending, slug)          │
│  4. wiki_read_run(page=slug)  ──SSH──▶  OtterWiki              │
│  5. Match pending files against subject's `watch` patterns      │
│  6. synthesize_subject(target, existing, matched_changes)       │
│     └─ builds system + user prompt                             │
│     └─ calls LLM (RAG context + Git diffs + existing page)     │
│  7. Append curation footer with timestamp                      │
│  8. wiki_write_run(page=slug, content=md) ──SSH──▶ OtterWiki   │
│  9. Update state: last_curated[slug], remove curated files     │
│  10. _update_home(subjects, state)                             │
│  11. Release _WORK_LOCK                                        │
└─────────────────────────────────────────────────────────────────┘
```

### State Management

The tool maintains a persistent state dictionary (`st`) that tracks:

- **`paused`** — Boolean flag for the background loop.
- **`last_curated`** — A dict mapping each subject slug to the UTC timestamp of its last curation.
- **`pending_files`** — A list of file paths from Git repos that haven't yet been incorporated into any wiki page.

State is persisted via `_save_state(st)` between actions, allowing the background loop to pick up where it left off.

### Concurrency & Safety

A `threading.Lock` (`_WORK_LOCK`) is used with non-blocking acquisition. If a step or reorganize is already in progress, subsequent requests are rejected with a "busy" message rather than queuing. This prevents duplicate LLM calls or conflicting writes.

### The `prune` Action

When invoked, `prune` lists all remote wiki pages via `_list_remote_pages()`, builds the allowed set from the current manifest slugs plus `home.md`, and deletes any page not in that set using `wiki_manage_run(action="delete")`. This keeps the wiki clean when subjects are removed from the manifest.

### The `reorganize` Action

This acquires the work lock, calls `optimize_taxonomy(st)` to restructure the subject hierarchy, reloads the manifest, saves state, and returns a summary. It's useful after major infrastructure changes that shift how services are categorized.

### LLM Prompt Structure

The system prompt enforces strict grounding — the LLM must use only facts from the provided RAG snippets and Git files, never invent details. The user prompt is assembled from four context blocks:

| Block | Source |
|---|---|
| Page title & Git change note | Subject manifest + `git_changed_files` |
| Existing wiki page (≤2500 chars) | `wiki_read_run` |
| RAG knowledge hits | Vector search against indexed repo content |
| Canonical Git files | Direct file reads from `IAC_DIR` / `RUNNER_DIR` |

This ensures every generated page is grounded in actual infrastructure state rather than hallucinated content.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 10:37 AM EST.*
