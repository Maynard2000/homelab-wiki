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

**Layer 1 — Explicit directives.** User-supplied `@` tags override everything:

- `@router` / `@3b` → **CHAT**
- `@14b` / `@tactician` → **CODE**
- `@32b` / `@35b` / `@strategist` / `@think` → **STRATEGY**

**Layer 2 — Length heuristic.** Prompts ≥ 601 characters are automatically escalated to **STRATEGY**.

**Layer 3 — Keyword triggers.** Two trigger sets are checked:

- *Strategy triggers:* `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd`.
- *Tool triggers:* `hardware`, `ram`, `status`, `health`, `scan`, `check`, `temp`, `uptime`, `inventory`, `search`, `rag`, `wiki`, `log`, `restart`, `deploy`, `git`, `gpu`, `service`, `node`, and others.

**Layer 4 — Short-prompt heuristic.** If the prompt is ≤ 4 words and contains no known hostnames or file extensions, it defaults to **CHAT**.

**Layer 5 — LLM fallback.** If all heuristics miss, the prompt (truncated to 500 chars) is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for one of the three tier words. On failure, a final keyword check defaults to **STRATEGY** or **CODE**.

### capability_gate.py — Intent & Tool Matching

After triage, the capability gate evaluates whether the prompt requires live cluster actions. It uses a **candidate-matching** approach:

1. **`_top_candidates(prompt, context, k=8)`** performs stem-based keyword scoring against the `REGISTRY` tool dictionary. Current-prompt stems score 3× in tool names and 2× in descriptions; context stems score 1×. The top 8 candidates are returned.
2. **`evaluate_capability_gate()`** applies fast-path rules before calling the LLM:
   - If `rag_search` is registered and the prompt mentions `lesson`, `oom`, `incident`, or `root cause`, it auto-matches `rag_search`, `read_file`, `grep_repo`.
   - If `curate_wiki` is registered and wiki-related keywords appear, it auto-matches accordingly.
   - Confirmation cues (`yes`, `confirm`, `go ahead`, `do it`) are detected against the previous assistant message to handle multi-turn tool staging.
3. The LLM call returns strict JSON with `intent`, `matched_tools`, `mutating` (boolean), and `missing_capability`.

The `_get_router_model()` function queries `ROUTER_URL/models` to discover the active model ID, falling back to `qwen2.5-3b-instruct`.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path / Method |
|--------|---------------|
| `homelab-iac` | `~/homelab-iac` (local) |
| `lab-runner` | `~/lab-runner` (local) |
| OtterWiki | SSH to `WIKI_HOST`, reads `/opt/otterwiki/app-data/repository` |

**Incremental sync** uses SHA-256 hashes cached in `~/.cache/raphael_rag_hashes.json`. Only files whose digest changed are re-indexed. Deleted files are detected by comparing previous vs. current hash keys. A `reset=True` flag forces a full rebuild.

**File filtering:** Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, `node_modules`, and `qdrant_storage` are skipped. All text passes through `redact_text()` before indexing.

The index endpoint is `RAG_URL/index`. The `_rag_node_label()` function resolves the RAG host's IP to a human-readable `hostname (IP)` label using `inventory.json`.

### history_budget.py — Context Window Management

Referenced in the wiki planner's watch list and file collection, `history_budget.py` ensures the conversation history sent to larger models stays within token limits. It is a core dependency of `runner.py` and the `_wiki_planner.py` orchestration layer.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Protocol | Purpose |
|----------|----------|---------|
| `ROUTER_URL/chat/completions` | HTTP POST | Tier triage + gate LLM calls |
| `ROUTER_URL/models` | HTTP GET | Discover active router model |
| `RAG_URL/index` | HTTP POST | Push docs to Qdrant |
| `WIKI_HOST` (SSH) | SSH | Fetch OtterWiki markdown |

### Wiki Planner Integration

`_wiki_planner.py` defines a page spec for `architecture/02-rag-and-triage.md` that watches all pipeline files:

```
"watch": ["capability_gate.py", "router_triage.py",
          "history_budget.py", "web.py", "runner.py",
          "sync_rag.py"]
```

This ensures the wiki page is regenerated whenever any core pipeline component changes. The planner collects source files from `RUNNER_DIR` and feeds them alongside a `rag_query` for context-aware documentation generation.

### Telemetry

`telemetry_payload.py` tags nodes with a `role_badge` of `CONTROL PLANE` (master) or `WORKER`, providing operational visibility into which nodes handle Tier-0 routing versus task execution.

### Data Flow Summary

```
User Prompt
  → router_triage.py (tier: CHAT/CODE/STRATEGY)
  → capability_gate.py (intent + tool match)
  → history_budget.py (trim context)
  → runner.py (dispatch to model or tool)
  → [optional] rag_search → Qdrant
  →

---
*Curated by Raphael from Git + RAG on 2026-12-20 07:12 AM EST.*
