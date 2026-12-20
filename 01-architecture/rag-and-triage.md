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

**Layer 1 — Explicit directives.** User-supplied `@`-mentions override everything: `@router` or `@3b` → CHAT; `@14b` or `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, `@think`, or prompts ≥ 601 characters → STRATEGY.

**Layer 2 — Keyword triggers.** A list of `strat_triggers` (e.g., `architect`, `refactor`, `ansible`, `playbook`, `systemd`) forces STRATEGY. Short prompts (≤ 4 words) with no known target host or file extension default to CHAT. A broader `tool_triggers` list (`hardware`, `status`, `scan`, `deploy`, `git`, `wiki`, `rag`, etc.) routes to CODE.

**Layer 3 — LLM fallback.** If no rule fires, the prompt is sent to `qwen2.5-3b-instruct` via `ROUTER_URL/chat/completions` with `max_tokens: 6` and `temperature: 0.0`. The response is parsed for one of the three tier words. On failure, a final keyword check defaults to STRATEGY or CODE.

### capability_gate.py — Intent & Tool Matching

After triage, `evaluate_capability_gate()` runs a second classification pass:

- **Candidate selection** (`_top_candidates`): A lightweight TF-style scorer matches prompt words (with 5-char stemming) against tool names and descriptions from `REGISTRY`. Top 8 candidates are passed to the LLM.
- **LLM classification**: The `GATE_PROMPT` instructs the 3B model to return strict JSON with `intent`, `matched_tools`, `mutating` (boolean), and `missing_capability`.
- **Hard-coded overrides**: Certain keyword patterns (e.g., `lesson`, `oom`, `incident`, `root cause`) bypass the LLM and directly assign `rag_search`, `read_file`, and `grep_repo` as matched tools. Confirmation cues (`yes`, `confirm`, `go ahead`) and tool-creation cues (`make a tool`, `scaffold a tool`) are also handled deterministically.
- **Model discovery**: `_get_router_model()` queries `ROUTER_URL/models` to auto-detect the served model ID, falling back to `qwen2.5-3b-instruct`.

### sync_rag.py — Vector Index Pipeline

The RAG sync tool rebuilds or incrementally updates the **Qdrant** vector index from three sources:

| Source | Path / Method |
|--------|---------------|
| `homelab-iac` | `~/homelab-iac` (local) |
| `lab-runner` | `~/lab-runner` (local) |
| `otterwiki` | SSH to `WIKI_HOST`, `/opt/otterwiki/app-data/repository` |

Only `.md`, `.yaml`, `.yml`, and `.py` files are indexed. Directories like `.git`, `.venv`, `__pycache__`, and `node_modules` are skipped. Each document is SHA-256 hashed (16-char prefix) and compared against `~/.cache/raphael_rag_hashes.json` for incremental updates. Deleted files are detected by diffing old vs. new hash keys. All text passes through `redact_text()` before indexing.

### history_budget.py — Context Window Management

Referenced in the wiki planner watch list and imported by `runner.py`, this module trims conversation history to fit within the model's token budget, ensuring the prompt + context stays within limits.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Role |
|----------|------|
| `ROUTER_URL` | OpenAI-compatible API for 3B triage/gate model |
| `RAG_URL` | Qdrant vector DB (`/index` endpoint for sync) |
| `WIKI_HOST` | OtterWiki server (SSH for doc collection) |

All three are configured in `config.py`. The `ROUTER_URL` must expose `/models` and `/chat/completions`. The `RAG_URL` must expose a `/index` endpoint for `sync_rag.py` to push documents.

### Wiki Planner Integration

`_wiki_planner.py` defines which files to watch and which RAG queries to use for each wiki page. The `architecture/02-rag-and-triage.md` page watches `capability_gate.py`, `router_triage.py`, `history_budget.py`, `web.py`, `runner.py`, and `sync_rag.py` — any change to these files triggers a wiki regeneration cycle.

### Data Flow Summary

```
User Prompt
  → router_triage.py (CHAT / CODE / STRATEGY)
  → capability_gate.py (intent + tool match)
  → history_budget.py (trim context)
  → runner.py (dispatch to model or tool)
  → [optional] rag_search → Qdrant
```

The entire Tier-0 pipeline runs on the **3B model** to preserve VRAM for downstream reasoning. The RAG index is updated independently via `sync_rag.py`, which can be triggered manually or on a schedule.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video Random-Access Memory — GPU memory. "VRAM isolation" means keeping small models on GPU so large models don't compete for space. |
| **RAG** | Retrieval-Augmented Generation — a technique where the model retrieves relevant documents from a vector store before answering, grounding responses in real data. |
| **TF** | Term Frequency — a simple scoring method counting how often words appear; used here for lightweight tool matching. |
| **SHA-256** | Secure Hash Algorithm (256-bit) — a cryptographic hash function used to detect file changes by comparing digests. |
| **Qdrant** | An open-source vector database that stores embeddings and performs similarity search, used as the RAG backend. |
| **Tier-0** | The first processing layer — lightweight routing/triage that runs before any heavy model inference. |
| **CHAT / CODE / STRATEGY** | The three

---
*Curated by Raphael from Git + RAG on 2026-12-20 04:12 AM EST.*
