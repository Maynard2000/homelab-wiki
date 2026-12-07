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
- **`pause` / `resume`** — Toggles the background curation loop on or off. When paused, no automatic steps run. When resumed, curation yields automatically when the user starts chatting.
- **`prune`** — Deletes any wiki pages that are no longer referenced by the current subject manifest (orphaned/legacy pages), keeping the wiki clean.

A threading lock (`_WORK_LOCK`) ensures only one curation step runs at a time, preventing race conditions.

### `_wiki_planner.py` — Prompt Construction & Git Awareness

This module is responsible for:

1. **Detecting changes**: The `git_changed_files` function identifies which files have been modified since the last curation pass. The `git_head` function captures the current HEAD commit.
2. **Synthesizing subjects**: The `synthesize_subject` function assembles a system prompt and user prompt, then calls the LLM. The system prompt instructs the model to act as Raphael and produce a structured deep-dive covering what is installed, what each component does, and how everything is wired together — strictly grounded in the provided RAG snippets and Git files.
3. **Managing paths**: Constants like `IAC_DIR` and `RUNNER_DIR` point to the relevant infrastructure-as-code and runner directories on disk.

### `_wiki_architect.py` — Taxonomy Management

This module loads the **manifest** — a structured list of wiki subjects, each with a `slug`, `title`, and `watch` list (file path patterns that indicate relevance). The `optimize_taxonomy` function can restructure this manifest when new services are added or old ones removed, ensuring the wiki's table of contents stays aligned with reality.

### `wiki_read.py`, `wiki_write.py`, `wiki_manage.py` — Wiki I/O

These three modules handle the actual read/write operations against OtterWiki:

- `wiki_read_run(page=...)` fetches the current Markdown content of a page (or returns `"Page not found"`).
- `wiki_write_run(page=..., content=...)` publishes content and returns a `"Published..."` confirmation.
- `wiki_manage_run(action="delete", src=...)` removes pages during pruning.

The `WIKI_REPO` constant in `wiki_manage.py` identifies the underlying wiki repository.

---

## How It Is Deployed and Wired Together

### Data Flow

```
Git Commits → git_changed_files() → pending file list
                                         ↓
RAG Knowledge Base → rag_ctx snippets ──→ synthesize_subject() → LLM (Raphael)
                                         ↓
Existing Wiki Page → wiki_read_run() ──→ Markdown output + timestamp footer
                                         ↓
                                    wiki_write_run() → OtterWiki published
```

1. **Change Detection**: `git_changed_files` scans the IaC and runner directories for modified files. These are stored as `pending_files` in a persistent state object.
2. **Subject Matching**: Each subject in the manifest has a `watch` list of file path patterns. The `_has_unmatched_files` and `_pick_next_subject` functions match pending files to subjects. If no subjects match, `optimize_taxonomy` may restructure the manifest first.
3. **Content Synthesis**: The LLM receives the system prompt (persona + formatting rules), the page title, recent Git diff notes, any existing page content (up to 2500 characters), RAG context snippets, and canonical Git file contents. It produces raw Markdown.
4. **Publication**: The synthesized Markdown is appended with a footer (`*Curated by Raphael (agx-orin) from Git + RAG on [timestamp].*`) and written to the wiki.
5. **State Tracking**: After each successful write, the subject's timestamp is recorded in `last_curated`, and the pending file list is trimmed of files that were consumed.

### Concurrency & Safety

- A `threading.Lock` (`_WORK_LOCK`) prevents overlapping curation steps.
- The `pause`/`resume` mechanism allows the user to halt background work during interactive sessions.
- The `prune` action cross-references all remote wiki pages against the current manifest's allowed slugs (plus `home.md`) and deletes anything orphaned.

### Connection Details

The tool connects to the wiki host via SSH using credentials from `config.py` (`SSH_KEY_PATH`, `SSH_USER`, `WIKI_HOST`), indicating the wiki runs on a separate machine accessible over the network. The `agx-orin` hostname in the footer confirms the curation runner executes on an NVIDIA Jetson AGX Orin device.

---

## Summary Table

| Action | What Happens | Lock Required |
|---|---|---|
| `status` | Returns paused/running state and last-curated timestamps | No |
| `step` | Curates one subject from Git + RAG context | Yes (`_WORK_LOCK`) |
| `reorganize` | Restructures the subject taxonomy | Yes (`_WORK_LOCK`) |
| `pause` | Sets `paused=True` in state | No |
| `resume` | Sets `paused=False` in state | No |
| `prune` | Deletes orphaned wiki pages not in manifest | No |

This system ensures the homelab wiki stays perpetually current without manual intervention — every infrastructure change eventually gets documented, organized, and published automatically.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 11:34 PM EST.*
