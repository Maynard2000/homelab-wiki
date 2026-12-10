# Wiki Automation & Curation Tools

## Overview

The Wiki Automation & Curation Tools are a suite of Python-based utilities that keep the homelab's internal wiki (OtterWiki) continuously up to date. Rather than requiring manual documentation effort, these tools inspect recent Git commits across the lab's infrastructure repositories, pull relevant context from a RAG (Retrieval-Augmented Generation) knowledge base, and then use an LLM — prompted as "Raphael, sole author of wiki.home" — to synthesize or update wiki pages automatically. The system runs on the `agx-orin` machine and supports both one-shot manual steps and a background curation loop that works through subjects one at a time.

Recent development has focused on four areas: **hardening the `create_tool` fence/think stripping and syntax retry logic**, **adding `reset_sandbox` to the mutating-tools confirmation gate**, **wiring a 180-second background hang-watchdog into task heartbeats and the ticket engine**, and **renaming `pi4-worker-01` to `worker-01`** across telemetry metadata, triage, and inventory.

---

## What Is Installed / Configured

| Component | Location | Purpose |
|---|---|---|
| `curate_wiki.py` | `lab-runner/tools/curate_wiki.py` | Main entry point; orchestrates all curation actions |
| `_wiki_planner.py` | `lab-runner/tools/_wiki_planner.py` | Builds LLM prompts, detects Git changes, synthesizes content |
| `_wiki_architect.py` | `lab-runner/tools/_wiki_architect.py` | Loads subject manifest, optimizes wiki taxonomy |
| `wiki_manage.py` | `lab-runner/tools/wiki_manage.py` | Low-level wiki CRUD (create, read, delete pages) |
| `wiki_read.py` | `lab-runner/tools/wiki_read.py` | Reads existing wiki page content |
| `wiki_write.py` | `lab-runner/tools/wiki_write.py` | Publishes new or updated wiki page content |
| `wiki_search.py` | `lab-runner/tools/wiki_search.py` | Searches the public web for docs, releases, troubleshooting |
| `capability_gate.py` | `lab-runner/capability_gate.py` | Intent detection and mutating-tool confirmation gate |

---

## What Each Service / Component Does

### `curate_wiki.py` — Orchestrator

The top-level entry point. It accepts a subject name, pulls recent Git diffs from the relevant infrastructure repo, queries the RAG knowledge base for context, and hands everything to `_wiki_planner.py` for LLM synthesis. The output is published via `wiki_write.py`.

### `_wiki_planner.py` — Prompt Builder & Synthesizer

Constructs the LLM prompt by combining:
- Recent commit messages and diffs
- RAG-retrieved context chunks
- The existing wiki page (if updating)

It then calls the LLM and returns the synthesized Markdown.

### `_wiki_architect.py` — Taxonomy Manager

Loads a subject manifest (the list of all wiki pages the lab should document) and ensures the wiki's structure stays organized. It can detect gaps and suggest new pages.

### `wiki_write.py` — Page Publisher

Pushes new or updated Markdown content to OtterWiki. After a successful write, a **Git post-commit hook** in `/opt/otterwiki/app-data/repository` triggers a re-indexer so the semantic vector RAG stays current.

### `wiki_search.py` — Web & Semantic Search

Searches the public web for up-to-date documentation, release notes, or troubleshooting info. It accepts a `query` argument and returns relevant results. A planned upgrade will embed the query via the `z170n` node and return the top 3–5 matching Markdown chunks from the sandbox using semantic vector retrieval.

### `capability_gate.py` — Intent & Mutation Gate

This module classifies incoming requests as read-only or mutating. It maintains a set of **mutating tools** that require explicit confirmation before execution:

- `remember_fact`
- `git_sync`
- `wiki_write`
- `wiki_manage`
- `restart_service`
- `update_topology_cfg`
- `create_tool`
- `save_skill`
- `reset_sandbox` *(recently added)*

When a mutating tool is detected, the gate returns `mutating: True`, which triggers a confirmation step before the action proceeds. Read-only tools like `read_file`, `repo_map`, `grep_repo`, and `read_inventory` are automatically appended to explicit tool matches to ensure context is always available.

---

## How It Is Deployed & Wired Together

### Data Flow

1. **Trigger** — A manual invocation or background curation loop calls `curate_wiki.py` with a subject.
2. **Git Diff** — `_wiki_planner.py` pulls recent commits from the relevant repo.
3. **RAG Context** — Relevant chunks are retrieved from the semantic vector RAG (backed by `sqlite-vec`).
4. **LLM Synthesis** — The planner builds a prompt and calls the LLM.
5. **Publish** — `wiki_write.py` pushes the result to OtterWiki.
6. **Re-index** — A Git post-commit hook in `/opt/otterwiki/app-data/repository` fires the re-indexer, keeping the vector store in sync.

### Capability Gate Wiring

The `capability_gate.py` module sits in front of all tool invocations. It:
- Scans the incoming request for tool names in its `REGISTRY`
- Checks whether any matched tool is in the `mutating_tools` set
- Returns an intent classification (`ACTION_AVAILABLE`) with the `mutating` flag
- Ensures core read-only tools (`read_file`, `repo_map`, `grep_repo`, `read_inventory`) are always available alongside any explicit tool match

### Recent Changes

- **`reset_sandbox` added to mutating gate** — The immutable overlayroot reset tool now requires confirmation, preventing accidental sandbox wipes. It passes `homelab-iac` `inventory.ini` and verifies boot timestamp changes post-reset.
- **`create_tool` hardening** — Fence/think stripping and syntax retry logic were hardened to reduce parse failures during tool creation.
- **180s hang-watchdog** — A background watchdog is wired into task heartbeats and the ticket engine, killing tasks that exceed 180 seconds without progress.
- **`worker-01` rename** — `pi4-worker-01` was renamed to `worker-01` across telemetry metadata, triage logic, and inventory files.

### Deployment

All infrastructure changes are codified in **Maynard2000/homelab-iac** via Ansible playbooks. The embedding service, indexer script, and Git hook are managed through these playbooks before being applied to the target nodes.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 03:17 PM EST.*
