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
- **Tool triggers:** `hardware`, `ram`, `status`, `health`, `scan`, `check`, `temp`, `uptime`, `inventory`, `search`, `rag`, `wiki`, `log`, `restart`, `deploy`, `git`, `gpu`, `service`, `node`, and others.

Short prompts (≤ 4 words) with no known target host or file extension default to CHAT.

**Layer 3 — LLM fallback.** If heuristics are inconclusive, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The model returns a single word: CHAT, CODE, or STRATEGY. If the LLM call fails, a final keyword check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

After triage selects a model tier, the capability gate determines **what the prompt actually needs**:

**Intent classification** produces one of three outcomes:

| Intent | Meaning |
|--------|---------|
| `REASONING` | Conceptual question; no live data needed |
| `ACTION_AVAILABLE` | Needs live data; matching tool exists |
| `ACTION_MISSING` | Needs external action; no tool available |

The gate also sets a **`mutating`** boolean — `true` only when the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit.

**Candidate tool selection** uses `_top_candidates()`, a lightweight scoring function that:

1. Extracts meaningful words (≥ 3 chars, stop-word filtered) from the prompt and prior context.
2. Stems words to 5 characters for fuzzy matching.
3. Scores each tool in `REGISTRY` by name-match (weight 3) and description-match (weight 2).
4. Returns the top 8 candidates with truncated descriptions (110 chars).

**Special-case shortcuts** bypass the LLM for known patterns:

- Incident keywords (`lesson`, `oom`, `status=9`, `incident`, `root cause`) auto-route to `rag_search`, `read_file`, `grep_repo`.
- Wiki curation keywords trigger `curate_wiki` if registered.
- Tool creation flows (`create a tool`, `build a tool`) and confirmation flows (`yes`, `confirm`, `go ahead`) are detected from prior assistant messages.

The model is discovered dynamically via `ROUTER_URL/models`, falling back to `qwen2.5-3b-instruct`.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path | Method |
|--------|------|--------|
| `homelab-iac` | `~/homelab-iac` | Local filesystem walk |
| `lab-runner` | `~/lab-runner` | Local filesystem walk |
| `otterwiki` | `/opt/otterwiki/app-data/repository` | SSH to `WIKI_HOST` |

**Incremental sync** uses SHA-256 hashes cached in `~/.cache/raphael_rag_hashes.json`. Only files whose digest changed are re-indexed. Deleted files are detected by comparing previous vs. current hash keys and removed from Qdrant.

**Filtering rules:**

- **Allowed extensions:** `.md`, `.yaml`, `.yml`, `.py`.
- **Skipped directories:** `.git`, `.venv`, `__pycache__`, `node_modules`, `archive`, `.pending_tools`, `qdrant_storage`.
- **Excluded files:** `inventory.json`, `static/sw.js`.
- All collected text passes through `redact_text()` before indexing.

A `reset=True` flag forces a full rebuild, clearing the hash cache and re-indexing everything.

## 3. Deployment & Wiring

### Endpoints & Ports

| Service | Config Key | Protocol |
|---------|------------|----------|
| Router LLM | `ROUTER_URL` | OpenAI-compat HTTP |
| Qdrant vector DB | `RAG_URL` | HTTP (`/index`) |
| OtterWiki host | `WIKI_HOST` | SSH |

All three are defined in `config.py` and consumed by their respective modules. The router endpoint exposes `/models` (for model discovery) and `/chat/completions` (for triage and gate classification). The Qdrant endpoint exposes `/index` for document upsert and delete operations.

### Execution Flow

```
User Prompt
  → router_triage.classify_tier()     # CHAT | CODE | STRATEGY
  → capability_gate.evaluate_capability_gate()  # intent + tools
  → history_budget (context trimming)
  → runner.py dispatches to model/tool
```

The RAG pipeline runs independently (typically via cron or manual trigger) and keeps the Qdrant index fresh so that `rag_search` tool calls return current documentation.

### Dependencies

- `config.py` — provides `ROUTER_URL`, `RAG_URL`, `WIKI_HOST`.
- `tools/REGISTRY` — dict of `{name: {desc, ...}}` used by candidate matching.
- `._exec` module — provides `redact_text()` and `run_ssh()` for secure file handling and remote wiki access.
- `inventory.json` — used by `_rag_node_label()` to resolve human-readable

---
*Curated by Raphael from Git + RAG on 2026-12-14 11:44 PM EST.*
