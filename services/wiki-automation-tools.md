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
| `sync_rag.py` | `lab-runner/` | Syncs wiki content into the Qdrant vector store |
| `capability_gate.py` | `lab-runner/` | Routes user intent to the correct tool; enforces safety |
| `harness_policy.py` | `lab-runner/` | Defines `MUTATING_TOOLS` list for safety invariants |

---

## What Each Service / Component Does

### `curate_wiki.py` — The Orchestrator

This is the top-level entry point. When the LLM (or a user) requests "curate the wiki," this script runs the full pipeline:

- **Subject discovery** — scans Git history across infrastructure repos to find changed or undocumented areas.
- **Page synthesis** — calls `_wiki_planner.py` to build an LLM prompt enriched with RAG context, then generates or updates a wiki page.
- **Homepage update** — refreshes `home.md` with links to newly curated pages.
- **RAG re-index** — triggers `sync_rag` so the new content is immediately searchable.

It tracks per-subject state (last curated timestamp, pending status, last error) so the curation loop can resume where it left off.

### `_wiki_planner.py` — Prompt Builder & Synthesizer

Detects which Git commits are relevant to a given subject, pulls matching documents from the RAG store, and assembles a structured LLM prompt. The prompt enforces the wiki's formatting rules (headings, mobile-friendly tables, Learning Corner glossary). The LLM's output is then passed to `wiki_write.py` for publication.

### `_wiki_architect.py` — Taxonomy Manager

Loads the subject manifest (a structured list of wiki topics) and ensures the wiki's page hierarchy stays organized. When new subjects emerge from Git changes, this component proposes where they fit in the taxonomy.

### `wiki_manage.py` & `wiki_write.py` — CRUD & Publishing

`wiki_manage.py` provides low-level operations: create, read, update, and delete individual wiki pages. `wiki_write.py` wraps this with publishing logic — it takes synthesized Markdown content, writes it to the OtterWiki repository, and commits the change.

### `sync_rag.py` — Vector Store Sync

After any wiki commit, `sync_rag.py` re-indexes the changed pages into **Qdrant**, the homelab's vector database. Recent commits added two critical behaviors:

- **Deleted-document path propagation** — when a wiki page is deleted, its path is sent to Qdrant so stale vectors are removed.
- **OtterWiki inclusion** — OtterWiki is now explicitly part of the sync scope, ensuring every commit triggers a Qdrant update.

### `capability_gate.py` — Intent Router & Safety Gate

This module parses user or LLM intent and maps it to registered tools. It distinguishes between **read-only tools** (`read_file`, `repo_map`, `grep_repo`, `search_output`) and **mutating tools** (`wiki_write`, `wiki_manage`, `restart_service`, `create_tool`, `save_skill`, `reset_sandbox`). When a mutating tool is matched, the gate flags the request accordingly so the harness can enforce approval or safety checks.

### `harness_policy.py` — Safety Invariant

Defines the canonical `MUTATING_TOOLS` list. Recent commit `f29edaa` synced the TOOL SAFETY INVARIANT prompt with this list, ensuring the LLM's system prompt and the runtime gate agree on which tools require caution.

---

## How It Is Deployed & Wired Together

### Data Flow

1. **Trigger** — A user says "curate the wiki" or a scheduled job invokes `curate_wiki.py` with `{"action": "curate"}`.
2. **Git scan** — `_wiki_planner.py` inspects recent commits across infrastructure repos to identify changed subjects.
3. **RAG retrieval** — Relevant documents are fetched from Qdrant via `rag_search` (kept inline when verified lessons match, per commit `c3af6f0`).
4. **LLM synthesis** — The assembled prompt is sent to the LLM on `agx-orin` (which has sufficient context window for heavy multi-file reasoning).
5. **Wiki write** — Output Markdown is published via `wiki_write.py` → OtterWiki repo commit.
6. **RAG sync** — `sync_rag.py` re-indexes the new/changed/deleted pages into Qdrant.
7. **State update** — `curate_wiki.py` records the timestamp and clears any prior error for the subject.

### Harness 4-Phase State Machine

The harness (commit `3b90bcc`) now runs every tool invocation through four explicit phases:

- **PLAN** — Determine which tool(s) to call based on intent.
- **VALIDATE** — Check safety invariants (is this a mutating tool? Does it need approval?).
- **EXECUTE** — Run the tool.
- **UPDATE_STATE** — Record results, update subject state, trigger downstream syncs.

### Watchdog & Ticket Engine Hardening

Commit `dac8ccd` added:

- **2-stage stall abort** — If a curation step stalls, the watchdog first attempts a gentle retry, then force-aborts after a second timeout.
- **Ticket dedup** — Prevents duplicate tickets for the same issue.
- **Max-seq IDs** — Ensures ticket IDs are monotonically increasing.
- **Secret redaction** — Strips credentials and tokens from any logged output or ticket body.

### Token Economy

Per `SYSTEM_PROMPT.md`, the system slices files with `repo_map` / `grep_repo` before reading full contents, keeps prompts lean for smaller-context nodes (`orin-nano`, `z170n` at 8K context), and reserves heavy multi-file reasoning for `agx-orin`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **RAG** | Retrieval-Augmented Generation | The wiki tools pull context from a vector store before prompting the LLM, ensuring synthesized pages are grounded in real lab data rather than hallucinated. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 06:20 AM EST.*
