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
| `wiki_write.py` | `lab-runner/tools/wiki_write.py` | Publishes new or updated wiki pages to OtterWiki |
| `wiki_search.py` | `lab-runner/tools/wiki_search.py` | Searches the wiki (keyword/regex today; semantic vector planned) |
| `capability_gate.py` | `lab-runner/capability_gate.py` | Enforces confirmation gates on mutating tools |

---

## What Each Service / Component Does

### `curate_wiki.py` — The Orchestrator

This is the top-level script you run (manually or via cron) to trigger a curation pass. It calls into the planner and architect modules, checks which wiki subjects have changed, and drives the LLM to produce updated Markdown.

### `_wiki_planner.py` — Prompt Builder & Synthesizer

The planner inspects recent Git commits across infrastructure repos, pulls matching context from the RAG knowledge base, and constructs a structured LLM prompt. The LLM (Raphael) then generates or updates the wiki page content. This is where the "periodic review" logic lives — it diffs what's changed and decides what needs a page refresh.

### `_wiki_architect.py` — Taxonomy Manager

Maintains the subject manifest that maps wiki pages to their canonical sources. It ensures the wiki taxonomy stays organized as new services or tools are added to the lab.

### `wiki_write.py` — Page Publisher

Pushes finalized Markdown to OtterWiki. After a successful write, a Git post-commit hook in `/opt/otterwiki/app-data/repository` triggers a re-indexer so the new content becomes searchable.

### `wiki_search.py` — Wiki Search Tool

Currently performs exact keyword/regex matching over SSH. A planned upgrade will embed the query via the `z170n` embedding service and return the top 3–5 matching Markdown chunks from the sandbox using semantic vector retrieval (sqlite-vec). The upgrade will be codified in Maynard2000/homelab-iac via Ansible playbooks.

### `capability_gate.py` — Mutating-Tool Safety Gate

This module intercepts any tool invocation and checks whether the requested tool is classified as **mutating**. If so, it requires explicit confirmation before execution. The current mutating-tools set is:

- `remember_fact`
- `git_sync`
- `wiki_write`
- `wiki_manage`
- `restart_service`
- `update_topology_cfg`
- `create_tool`
- `save_skill`
- `reset_sandbox` *(recently added)*

When a mutating tool is matched, the gate returns `{"mutating": True}` so the caller can enforce a confirmation step. Read-only tools like `read_file`, `repo_map`, `grep_repo`, and `read_inventory` are automatically appended to any explicit tool list to ensure the LLM has baseline context.

---

## How It's Wired Together

### Data Flow

1. **Trigger** — `curate_wiki.py` is invoked (manually or on a schedule).
2. **Change Detection** — `_wiki_planner.py` scans Git history for recent commits across lab repos.
3. **Context Retrieval** — Relevant RAG snippets are pulled based on changed subjects.
4. **Synthesis** — The planner builds an LLM prompt; Raphael generates updated Markdown.
5. **Publishing** — `wiki_write.py` pushes the page to OtterWiki's Git-backed repository.
6. **Re-indexing** — A post-commit hook in `/opt/otterwiki/app-data/repository` fires automatically, re-indexing the new content for search.
7. **Search** — `wiki_search.py` queries the index (keyword today, semantic vector after upgrade).

### Safety & Watchdog

- **Confirmation Gate**: `capability_gate.py` blocks mutating tools (including the newly added `reset_sandbox`) until explicit confirmation is provided.
- **Hang Watchdog**: A 180-second background watchdog monitors task heartbeats. If a task stops reporting within 180 seconds, the watchdog flags it and integrates with the ticket engine to log the stall.

### Deployment

All infrastructure configuration — including the embedding service, indexer script, and Git hook for the semantic vector RAG upgrade — is codified in **Maynard2000/homelab-iac** via Ansible playbooks. The `reset_sandbox` tool uses the homelab-iac `inventory.ini` and verifies a boot timestamp change to confirm the immutable overlayroot reset completed successfully.

### Recent Rename

The node formerly known as `pi4-worker-01` has been renamed to `worker-01` across all telemetry metadata, triage logic, and inventory files. Any references to the old hostname in documentation or configuration are stale.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 09:33 PM EST.*
