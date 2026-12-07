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
- **`pause` / `resume`** — Toggles the background curation loop on or off. When paused, no automatic steps run. When resumed, curation yields automatically when the owner is chatting with the assistant.
- **`prune`** — Removes legacy or orphan pages from the wiki that no longer correspond to any subject in the manifest (except `home.md`, which is always preserved).

A threading lock (`_WORK_LOCK`) ensures only one curation step or reorganization runs at a time. If a step is already in progress, subsequent requests are rejected with a "busy" message.

### `_wiki_planner.py` — Prompt Construction & Synthesis

This module does the heavy lifting of content generation. It:

1. **Detects Git changes** via `git_changed_files` and `git_head`, comparing the current state of infrastructure repos (tracked under `IAC_DIR` and `RUNNER_DIR`) against what was last curated.
2. **Builds a system prompt** that instructs the LLM to act as "Raphael, sole author of wiki.home" and produce a crisp, grounded deep-dive (600–1100 words) covering what is installed, what each component does, and how it is wired together.
3. **Assembles a user prompt** from four context blocks: the page title, a diff note summarizing recent Git changes, the existing wiki page content (truncated to 2500 characters), and RAG knowledge hits plus canonical Git file contents.
4. **Calls `synthesize_subject`**, which sends the assembled prompt to the LLM and returns the generated Markdown.

### `_wiki_architect.py` — Taxonomy Management

Provides `load_manifest` (reads the current subject list with slugs, titles, and watch patterns) and `optimize_taxonomy` (restructures the subject hierarchy when the infrastructure has grown or changed significantly). This is called automatically during a `step` if unmatched pending files exist and no explicit subject was requested, or manually via the `reorganize` action.

### `wiki_read.py` / `wiki_write.py` / `wiki_manage.py` — Wiki I/O

These three modules handle all interaction with the OtterWiki repository:

- `wiki_read_run(page=...)` fetches the current Markdown content of a page (returns `"Page not found"` if it doesn't exist yet).
- `wiki_write_run(page=..., content=...)` publishes or overwrites a page and returns a `"Published"` confirmation.
- `wiki_manage_run(action="delete", src=...)` deletes a page, used by the `prune` action.

All three communicate with the wiki host over SSH using credentials from `config.py`.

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
  _pick_next_subject() ──► target subject + matched changes
        │
        ▼
  wiki_read_run() ──► existing page content (or empty)
        │
        ▼
  synthesize_subject(target, existing, matched_changes)
        │  (LLM call with system + user prompt)
        ▼
  wiki_write_run() ──► publishes new Markdown + footer
        │
        ▼
  _save_state() ──► updates last_curated timestamp,
                     removes curated files from pending
        │
        ▼
  _update_home() ──► refreshes the wiki home page index
```

### State Management

Curation state is persisted (via `_save_state`) and includes:

- **`paused`** — boolean flag for the background loop.
- **`last_curated`** — a dict mapping each subject slug to its last curation timestamp (UTC).
- **`pending_files`** — the list of Git-changed files not yet incorporated into any wiki page.

After a successful write, the footer stamped on each page reads:

> *Curated by Raphael (`agx-orin`) from Git + RAG on 2025-01-15 14:30 UTC.*

### Concurrency & Safety

- A `_WORK_LOCK` (threading lock) prevents overlapping curation steps or reorganizations.
- The `prune` action cross-references remote pages against the manifest's allowed slugs (plus `home.md`) and deletes anything orphaned.
- The `reorganize` action reloads the manifest after taxonomy optimization so subsequent steps use the updated subject list.

### Connection Details

All remote wiki operations use SSH. The `config.py` module exposes three constants — `SSH_KEY_PATH`, `SSH_USER`, and `WIKI_HOST` — that the wiki I/O modules use to reach the OtterWiki server. The tool itself executes locally on `agx-orin` as part of the `lab-runner` tool suite, invoked by the assistant framework with a JSON payload like:

```json
{"action": "step", "subject": "networking"}
```

or simply `{"action": "step"}` to let the system pick the next subject with pending changes.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 08:26 AM EST.*
