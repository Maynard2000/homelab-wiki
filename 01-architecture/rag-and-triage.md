# Capability Gate, Context Budget & RAG Pipeline

## 1. Purpose & Architecture

The **Capability Gate** subsystem is the **Tier-0 intelligence layer** of lab-runner. It ensures user prompts are routed to the correct model and tool set based on complexity, while achieving **VRAM isolation** — a small 3B model handles routing and triage so that larger models (14B, 32B+) are reserved for actual reasoning and task execution.

The pipeline flows through four sequential components:

1. **`router_triage.py`** — Classifies prompts into three tiers: **CHAT**, **CODE**, or **STRATEGY**.
2. **`capability_gate.py`** — Determines intent, matches candidate tools, and flags mutating operations.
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

This script classifies prompts using a **three-layer decision cascade**:

**Layer 1 — Explicit directives.** User-supplied `@` tags override all heuristics:

| Tag | Tier |
|-----|------|
| `@router`, `@3b` | CHAT |
| `@14b`, `@tactician` | CODE |
| `@32b`, `@35b`, `@strategist`, `@think` | STRATEGY |

Prompts ≥ 601 characters also auto-escalate to STRATEGY.

**Layer 2 — Keyword heuristics.** Two trigger lists are checked in order:

- **Strategy triggers:** `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd`.
- **Tool triggers:** `hardware`, `ram`, `status`, `health`, `scan`, `check`, `deploy`, `git`, `wiki`, `rag`, `service`, `gpu`, etc.

Short prompts (≤ 4 words) with no known host or file-extension targets default to CHAT.

**Layer 3 — LLM fallback.** If heuristics are inconclusive, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for one of the three tier keywords. If the LLM call fails, a final keyword check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

The gate evaluates each prompt against the **tool registry** (`REGISTRY` from `tools/`) and returns a structured JSON verdict:

```json
{
  "intent": "REASONING | ACTION_AVAILABLE | ACTION_MISSING",
  "matched_tools": ["tool_name"],
  "mutating": true/false,
  "missing_capability": "description or null"
}
```

**Intent classification rules:**

- **REASONING** — Purely conceptual questions needing no live cluster data, repo scan, or history lookup.
- **ACTION_AVAILABLE** — Request to inspect, audit, or read live state where a matching tool exists in `REGISTRY`.
- **ACTION_MISSING** — User commands an action no registered tool can perform.

**Candidate matching** (`_top_candidates`) uses a lightweight TF-style scoring approach: it extracts stemmed keywords from the prompt (weight 3 for name matches, 2 for description matches) and context words (weight 1), then returns the top 8 tools by score. Stop words are filtered out.

**Special-case overrides** run before the LLM call:

- Prompts mentioning `lesson`, `oom`, `incident`, or `root cause` auto-match `rag_search`, `read_file`, and `grep_repo`.
- Tool creation flows (`create_tool`) are detected via cue phrases like "make a tool" or "scaffold a tool", with confirmation handling for staged operations.
- Mutating operations are flagged `true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit.

The gate model is resolved dynamically from `ROUTER_URL/models`, falling back to `qwen2.5-3b-instruct`.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path | Method |
|--------|------|--------|
| homelab-iac | `~/homelab-iac` | Local filesystem scan |
| lab-runner | `~/lab-runner` | Local filesystem scan |
| OtterWiki | `wiki.home` remote | SSH + Python collector |

**Incremental sync** uses SHA-256 hashes cached in `~/.cache/raphael_rag_hashes.json`. Only files whose digest changed (or were deleted) are re-indexed. A `reset=True` flag forces a full rebuild.

**File filtering:** Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, and `archive` are skipped. All text passes through `redact_text()` before indexing to strip secrets.

**Wiki collection** runs an SSH command against `WIKI_HOST`, executing a Python one-liner that walks `/opt/otterwiki/app-data/repository` for `.md` files and returns them as JSON.

### history_budget.py & runner.py

`history_budget.py` manages the conversation context window, trimming older messages to stay within the model's token limit. `runner.py` is the final dispatch point — it receives the tier classification and gate verdict, then routes the prompt to the appropriate model endpoint or executes matched tools in a loop.

## 3. Deployment & Wiring

### File Watch & Wiki Sync

The `_wiki_planner.py` module tracks these files for change detection:

- `capability_gate.py`, `router_triage.py`, `history_budget.py`
- `web.py`, `runner.py`, `sync_rag.py`

When any watched file changes, the wiki planner can regenerate the corresponding documentation page (`architecture/02-rag-and-triage.md`).

### Key Configuration Values

| Setting | Source | Purpose |
|---------|--------|---------|
| `ROUTER_URL` | `config.py` | OpenAI-compatible endpoint for 3B model |
| `RAG_URL` | `config.py` | Qdrant vector DB endpoint |
| `WIKI_HOST` | `config.py` | Remote host for OtterWiki SSH access |
| `REGISTRY` | `tools/` | Tool name → metadata mapping |

### Network Dependencies

- **ROUTER_URL** must expose `/models` and `/chat/completions` (OpenAI-compatible API).
- **RAG_URL** must expose a `/index` endpoint for Qdrant upsert operations.
- **WIKI_HOST** must accept SSH connections for remote wiki file collection.
- All LLM calls use short timeouts (2–2.5 seconds) to keep Tier-0 latency minimal.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|

---
*Curated by Raphael from Git + RAG on 2026-12-14 03:08 PM EST.*
