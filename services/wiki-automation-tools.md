# Wiki Automation & Curation Tools

## Overview

The Wiki Automation & Curation Tools are a suite of Python-based utilities that keep the homelab's internal wiki (OtterWiki) continuously up to date. Rather than requiring manual documentation effort, these tools inspect recent Git commits across the lab's infrastructure repositories, pull relevant context from a RAG (Retrieval-Augmented Generation) knowledge base, and then use an LLM — prompted as "Raphael, sole author of wiki.home" — to synthesize or update wiki pages automatically. The system runs on the `agx-orin` machine and supports both one-shot manual steps and a background curation loop that works through subjects one at a time.

Recent development has focused on four areas: **syncing the TOOL SAFETY INVARIANT with `harness_policy.MUTATING_TOOLS`**, **hardening the watchdog and ticket engine with 2-stage stall abort, ticket dedup, max-seq IDs, and secret redaction**, **refactoring the harness into a 4-phase state machine (PLAN → VALIDATE → EXECUTE → UPDATE_STATE)**, and **wiring OtterWiki into `sync_rag` with deleted-document path propagation on every commit**.

---

## What Is Installed / Configured

| Component | Location | Purpose |
|---|---|---|
| `curate_wiki.py` | `lab-runner/tools/` | Main entry point; orchestrates all curation actions |
| `_wiki_planner.py` | `lab-runner/tools/` | Builds LLM prompts, detects Git changes, synthesizes content |
| `_wiki_architect.py` | `lab-runner/tools/` | Loads subject manifest, optimizes wiki taxonomy |
| `wiki_manage.py` | `lab-runner/tools/` | Low-level wiki CRUD (create, read, delete pages) |
| `wiki_write.py` | `lab-runner/tools/` | Publishes new or updated wiki pages to OtterWiki |
| `wiki_search.py` | `lab-runner/tools/` | Searches OtterWiki pages by keyword or semantic query |
| `sync_rag.py` | `lab-runner/tools/` | Incremental RAG sync; now includes OtterWiki and deleted-doc paths |
| `capability_gate.py` | `lab-runner/` | Intent classifier; gates mutating vs. read-only tool calls |
| `harness_policy.py` | `lab-runner/` | Defines `MUTATING_TOOLS` set; single source of truth for safety |

---

## What Each Service / Component Does

### `curate_wiki.py` — The Orchestrator

This is the top-level entry point. When invoked with `{"action": "curate"}`, it runs the full pipeline: subject discovery, page synthesis (including the mandatory Learning Corner / TLA glossary), homepage (`home.md`) updates, and RAG re-indexing. It tracks per-slug state — recording timestamps on successful curation (`_curated`) and clearing `last_error` on recovery.

### `_wiki_planner.py` — Prompt Builder & Synthesizer

Detects which Git commits have changed since the last curation pass, pulls relevant RAG context, and constructs the LLM prompt that instructs Raphael to write or update a wiki page. It enforces the page structure rules (headings, mobile tables, TLA glossary).

### `_wiki_architect.py` — Taxonomy Manager

Loads the subject manifest (the list of all wiki topics the lab tracks) and optimizes the wiki taxonomy — deciding which subjects need new pages, which need updates, and how they interlink.

### `wiki_manage.py` / `wiki_write.py` / `wiki_search.py` — CRUD Layer

These three tools handle the mechanical operations: creating pages, reading existing content, deleting stale pages, and searching by keyword or semantic similarity. `wiki_write` publishes to OtterWiki; `wiki_search` queries the index.

### `sync_rag.py` — Incremental Knowledge Sync

On every commit, `sync_rag` now includes OtterWiki pages in the sync to Qdrant (the vector database). Critically, it also sends **deleted document paths** so that removed wiki pages are purged from the vector store — preventing stale RAG hits.

### `capability_gate.py` — Safety Gate

Classifies incoming intents and determines which tools to invoke. It distinguishes **mutating tools** (those that change state: `sync_rag`, `wiki_write`, `wiki_manage`, `restart_service`, `update_topology_cfg`, `create_tool`, `save_skill`, `reset_sandbox`) from read-only tools (`read_file`, `repo_map`, `grep_repo`, `search_output`, etc.). Mutating tools require explicit confirmation before execution.

### `harness_policy.py` — Single Source of Truth

Defines the `MUTATING_TOOLS` set. The recent commit `f29edaa` synced the TOOL SAFETY INVARIANT in the system prompt with this canonical set, ensuring the LLM never hallucinates a tool as safe when it's actually mutating.

---

## How It's Deployed & Wired Together

### 4-Phase State Machine (Harness)

The harness was refactored (`3b90bcc`) into an explicit four-phase state machine:

1. **PLAN** — Classify intent, select tools, build execution plan.
2. **VALIDATE** — Check safety gates; confirm mutating tools with user.
3. **EXECUTE** — Run selected tools in sequence.
4. **UPDATE_STATE** — Persist results, update telemetry, trigger downstream syncs.

This replaces the previous implicit flow and makes each phase independently testable.

### Watchdog & Ticket Engine Hardening

The watchdog now uses a **2-stage stall abort**: a first timeout triggers a warning/retry, and a second timeout triggers a hard abort. The ticket engine gained **ticket dedup** (no duplicate tickets for the same issue), **max-seq IDs** (monotonically increasing ticket identifiers), and **secret redaction** (credentials are stripped from ticket bodies before storage).

### Data Flow

```
Git commit → sync_rag.py → Qdrant (vector DB)
                ↓
         OtterWiki pages indexed
         Deleted paths purged

curate_wiki.py → _wiki_planner.py → LLM (Raphael)
       ↓                                    ↓
  _wiki_architect.py              wiki_write.py → OtterWiki
       ↓                                    ↓
  Subject manifest              sync_rag.py → Qdrant (re-index)
```

### RAG Search Behavior

The recent commit `c3af6f0` keeps `rag_search` inline when verified lessons match — meaning if the RAG system finds a high-confidence match for a known lesson, it returns results directly without re-invoking the full curation pipeline. This reduces latency and token usage.

### Compute & Token Economy

Per `SYSTEM_PROMPT.md`, prompts are kept lean for nodes with 8K context windows (`orin-nano`, `z170n`), while heavy multi-file reasoning is reserved for `agx-orin`. Files are sliced via `repo_map` / `grep_repo` before reading to minimize token consumption.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **RAG** | Retrieval-Augmented Generation | The wiki tools pull context from a RAG index (Qdrant) before synthesizing pages, ensuring factual grounding |
| **LLM** | Large Language Model | The synthesis engine; prompted as "Raphael" to write wiki content |
| **CRUD** | Create, Read, Update, Delete | The basic operations `wiki_manage.py` exposes for page lifecycle |
| **CI/CD** | Continuous Integration / Continuous Deployment | Git commits trigger `sync_rag` automatically, keeping the knowledge base fresh |
| **TTL** | Time To Live | Used in cache/RAG contexts to expire stale entries; relevant to sync freshness |
| **KV-cache** | Key-Value Cache | In LLM inference, caches attention keys/values across tokens; affects token economy on 8K-context nodes |
| **MoE** | Mixture of Experts | Architecture pattern where only a subset of model parameters activate per token; relevant to local model efficiency |
| **STT/TTS** | Speech-to-Text / Text-to-S

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 02:36 AM EST.*
