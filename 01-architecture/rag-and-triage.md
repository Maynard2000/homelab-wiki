# Capability Gate, Context Budget & RAG Pipeline

## 1. Purpose & Architecture

The **Capability Gate** subsystem is the **Tier-0 intelligence layer** of lab-runner. It ensures user prompts are routed to the correct model and tool set based on complexity, while achieving **VRAM isolation** — a small 3B model handles routing and triage so that larger models (14B, 32B+) are reserved for actual reasoning and task execution.

The pipeline flows through four sequential components:

1. **`router_triage.py`** — Classifies prompts into three tiers: **CHAT**, **CODE**, or **STRATEGY**.
2. **`capability_gate.py`** — Determines intent (`REASONING`, `ACTION_AVAILABLE`, `ACTION_MISSING`), matches candidate tools from the registry, and flags mutating operations.
3. **`history_budget.py`** — Manages context window size to stay within token limits.
4. **`runner.py`** — Dispatches the prompt to the appropriate model or tool.

A parallel **RAG pipeline** (`sync_rag.py` → Qdrant) maintains a vector index of homelab documentation, wiki pages, and repo files, enabling `rag_search` tool calls for grounded answers.

### Key Design Decisions

| Component | Model | Purpose |
|-----------|-------|---------|
| Triage | `qwen2.5-3b-instruct` | Fast tier classification |
| Capability Gate | `qwen2.5-3b-instruct` | Intent + tool matching |
| Reasoning | 14B / 32B+ (routed) | Task execution |

Both `router_triage.py` and `capability_gate.py` share the `ROUTER_URL` endpoint, which is OpenAI-compatible (`/chat/completions` and `/models`). This minimizes routing overhead by reusing a single lightweight model instance.

## 2. Configuration & Components

### router_triage.py — Tier Classification

This script classifies prompts using a **multi-layer decision cascade**:

**Layer 1 — Explicit directives.** User-supplied `@`-mentions override everything: `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, or `@think` → STRATEGY. Prompts ≥ 601 characters also auto-escalate to STRATEGY.

**Layer 2 — Keyword triggers.** Strategy keywords (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`) force STRATEGY. Tool keywords (`hardware`, `status`, `scan`, `check`, `deploy`, `git`, `wiki`, `rag`, `gpu`, `service`, etc.) force CODE. Short prompts (≤ 4 words) with no known target host or file extension default to CHAT.

**Layer 3 — LLM fallback.** If no keyword match fires, the prompt is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The system prompt instructs the model to reply with exactly one word: CHAT, CODE, or STRATEGY.

**Layer 4 — Default.** If the LLM call fails or returns an unrecognised response, the script falls back to keyword matching and defaults to CODE.

### capability_gate.py — Intent & Tool Matching

After triage selects a tier, the capability gate determines *what kind of action* is needed:

- **`REASONING`** — Purely conceptual questions, math, or standalone coding help needing no live cluster data.
- **`ACTION_AVAILABLE`** — The user requests a live operation (scan, audit, check, deploy) *and* a matching tool exists in `REGISTRY`.
- **`ACTION_MISSING`** — The user commands an action no registered tool can perform.

The gate also sets a **`mutating`** flag — `true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit. This flag drives confirmation prompts before destructive operations.

**Candidate tool selection** (`_top_candidates`) uses a lightweight TF-style scoring function: it extracts stemmed keywords from the prompt (weight 3 for name matches, 2 for description matches) and context (weight 1), then returns the top 8 tools from `REGISTRY`. This avoids expensive embedding lookups at routing time.

**Special-case shortcuts** are hardcoded for common patterns: incident-related keywords (`lesson`, `oom`, `status=9`, `root cause`) auto-route to `rag_search`, `read_file`, and `grep_repo`. Wiki curation requests route to `curate_wiki`. Tool-creation confirmations (`"yes"`, `"confirm"`, `"go ahead"`) are detected via `prev_assistant` context matching.

The gate queries `ROUTER_URL/models` to discover the active model ID, falling back to `qwen2.5-3b-instruct` if the endpoint is unreachable.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path | Content |
|--------|------|---------|
| `homelab-iac` | `~/homelab-iac` | `.md`, `.yaml`, `.yml`, `.py` |
| `lab-runner` | `~/lab-runner` | `.md`, `.yaml`, `.yml`, `.py` |
| `otterwiki` | SSH → `WIKI_HOST` | `/opt/otterwiki/app-data/repository/*.md` |

Incremental updates are tracked via a **SHA-256 hash cache** at `~/.cache/raphael_rag_hashes.json`. Only files whose content digest has changed are re-indexed. Stale entries (files deleted since last sync) are detected and removed. The `reset` flag forces a full rebuild.

Files are **redacted** via `redact_text()` before indexing to prevent secrets from entering the vector store. Skipped directories include `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, and `qdrant_storage`.

Wiki documents are fetched over SSH using `run_ssh(WIKI_HOST, cmd)` with a 12-second timeout, collecting all `.md` files from the OtterWiki repository directory.

### history_budget.py & runner.py

`history_budget.py` trims conversation history to fit within the model's context window. `runner.py` is the final dispatcher — it receives the tier, intent, and matched tools, then routes the prompt to the appropriate model endpoint or executes tool calls in a loop.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Protocol | Purpose |
|----------|----------|---------|
| `ROUTER_URL` | HTTP (OpenAI-compat) | Triage + gate inference |
| `RAG_URL` | HTTP (Qdrant API) | Vector search + index |
| `WIKI_HOST` | SSH | OtterWiki doc retrieval |

All three are defined in `config.py` and consumed by the pipeline scripts.

### Wiki Planner Integration

`_wiki_planner.py` defines **watch lists** that trigger wiki page regeneration when source files change. The architecture page (`architecture/02-rag-and-triage.md`) watches: `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, and `sync_rag.py`. This ensures documentation stays in sync with code changes.

### Data Flow Summary

```
User Prompt
  → router_triage.py (tier: CHAT/CODE/STRATEGY)
  → capability_gate.py (intent + tools + mutating flag)
  → history_budget.py (context trimming)
  → runner.py (model dispatch or tool loop)
  → [optional] rag_search → Qdrant (RAG_URL)
```

The entire Tier-0 pipeline runs on the **control plane** node and completes in under 3 seconds for typical prompts, keeping the lightweight 3B model resident in VR

---
*Curated by Raphael from Git + RAG on 2026-12-17 02:45 PM EST.*
