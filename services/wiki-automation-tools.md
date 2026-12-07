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

A threading lock (`_WORK_LOCK`) ensures only one curation step or reorganization runs at a time. If a second request arrives while one is in progress, it is rejected with a "busy" message.

### `_wiki_planner.py` — Prompt Construction & Synthesis

This module does the heavy lifting of content generation. It:

1. **Detects Git changes** via `git_changed_files` and `git_head`, comparing the current HEAD against the last curated state to identify which files have been modified.
2. **Builds a system prompt** that instructs the LLM to act as "Raphael, sole author of wiki.home" and produce a 600–1100 word Markdown deep-dive covering what is installed, what each component does, and how it is wired together — strictly grounded in the provided RAG snippets and Git files.
3. **Assembles the user prompt** from four context blocks: the page title, recent Git change notes, the existing wiki page content (truncated to 2500 characters), RAG knowledge hits, and canonical Git file contents.
4. **Calls `synthesize_subject`** which sends the assembled prompt to the LLM and returns the generated Markdown.

It also exports `IAC_DIR` and `RUNNER_DIR` path constants used to locate the infrastructure-as-code and runner repositories for Git diffing.

### `_wiki_architect.py` — Taxonomy Management

This module handles the structural organization of the wiki:

- **`load_manifest`** — Reads the subject manifest (a list of subjects, each with a `slug`, `title`, and `watch` patterns) that defines which wiki pages should exist.
- **`optimize_taxonomy`** — Analyzes the current subject list against recent changes and restructures the hierarchy if the infrastructure has evolved enough that the old categorization no longer fits. This is called automatically during a `step` if unmatched pending files exist, or manually via the `reorganize` action.

### `wiki_manage.py`, `wiki_read.py`, `wiki_write.py` — Wiki I/O

These three modules provide the low-level interface to OtterWiki:

- **`wiki_manage.py`** exposes a `run` function that handles create, read, and delete operations against the wiki repository (`WIKI_REPO`).
- **`wiki_read.py`** reads the current Markdown content of a given page by slug.
- **`wiki_write.py`** publishes (creates or overwrites) a page with new content, returning a "Published" confirmation on success.

### `config.py` — Connection Details

A simple configuration module holding three constants: `SSH_KEY_PATH`, `SSH_USER`, and `WIKI_HOST`. These are imported by the other modules to establish SSH connectivity to the wiki host.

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
  _pick_next_subject() ──► matches pending files to subject "watch" patterns
        │
        ▼
  wiki_read_run() ──► existing page Markdown (or empty)
        │
        ▼
  synthesize_subject() ──► LLM call with system + user prompt
        │                    (RAG context + Git diffs + existing page)
        ▼
  wiki_write_run() ──► publishes updated page to OtterWiki
        │
        ▼
  _save_state() ──► records last_curated timestamp, clears matched pending files
        │
        ▼
  _update_home() ──► refreshes the home.md index page
```

### Concurrency & State

- A `_WORK_LOCK` (threading lock) prevents overlapping curation steps. The `step` and `reorganize` actions both acquire this lock non-blockingly; if it's already held, the action returns immediately with a "busy" message.
- Curation state (paused flag, `last_curated` timestamps per subject, `pending_files` list) is persisted via `_save_state` and `_load_state`, allowing the tool to resume across invocations.

### Pruning Logic

When the `prune` action runs, it lists all remote wiki pages via `_list_remote_pages()`, compares them against the set of allowed slugs from the current manifest (plus `home.md`), and deletes any orphans using `wiki_manage_run(action="delete")`. This keeps the wiki clean as subjects are retired or renamed.

### LLM Prompt Structure

The system prompt enforces strict grounding: the LLM must use only the provided RAG snippets and Git files, never invent details, and output raw Markdown starting with `# <Title>`. The user prompt delivers four context blocks — page title, Git change notes, existing wiki content (capped at 2500 chars), and RAG knowledge hits — giving the model everything it needs to produce an accurate, updated page.

### Footer & Attribution

Every curated page receives an automated footer: `*Curated by Raphael (agx-orin) from Git + RAG on <timestamp>.*` — making it clear which pages are machine-generated and when they were last updated.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 04:04 AM EST.*
