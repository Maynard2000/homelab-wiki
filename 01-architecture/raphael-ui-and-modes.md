# Raphael Web Control Plane: Modes (Agent, Brainstorm, Raw) & Wizards

## 1. Purpose & Architecture

The [Raphael](/glossary#raphael) [Control Plane](/glossary#control-plane) is the primary web interface for the homelab AI harness. It decouples **compute node selection** (which [LLM](/06-learning/how-rag-works) handles the request) from **operating behavior** (how the harness processes that request). This separation lets the operator switch between autonomous tool execution, conversational ideation, and stateless benchmarking without reconfiguring infrastructure.

The backend is a FastAPI application (`web.py`) that receives chat requests containing two orthogonal parameters:

- **`target_node`** — routes to a specific `llama-server` endpoint or lets the tier classifier decide (`auto`).
- **`mode`** — selects the operating behavior (`agent`, `brainstorm`, or `raw`).

The frontend (`static/index.html`, `app.js`, `raphael.css`) renders a persistent control strip with two selector groups (`NODE` and `MODE`), persisted in `localStorage` under keys `raphael_node` and `raphael_mode`. The `<body>` element carries `data-mode`, which drives CSS custom properties for distinct visual themes per mode.

The workspace is organized into exclusive navigation tabs — **Chat**, **Machines**, **Mailbox**, and **Metrics** — toggled via `switchWorkspaceTab()`. Only one tab is visible at a time; the input dock hides when viewing Machines or Mailbox.

## 2. Configuration & Components

### Operating Modes

| Mode | Behavior | Tools | History |
|------|----------|-------|---------|
| `agent` | Full capability gate, staging/approval | Full `REGISTRY` | Persisted |
| `brainstorm` | Lightweight conversational prompt | Disabled | Persisted |
| `raw` | Stateless benchmark, no preamble | Disabled | Cleared |

In **agent** mode, the harness runs `evaluate_capability_gate()` to classify intent (`REASONING`, `ACTION_AVAILABLE`, etc.), loads the full tool catalog (`REGISTRY`), applies four-zone KV prompt prefixes via `apply_four_zone_prefix()`, and enforces staging/approval gates (`STAGED_PATCH`, `STAGED_TOOL`). Mutating tool calls require explicit confirmation words (`yes`, `confirm`, `proceed`, `@force`, etc.) before execution.

In **brainstorm** mode, the capability gate is bypassed — the gate is forced to `{"intent": "REASONING", "matched_tools": [], "mutating": False}`. All cluster tools are disabled. A lightweight conversational system prompt focuses on architecture, trade-offs, and conceptual clarity without unprompted code dumps.

In **raw** mode, conversation history is cleared (`llm_saved = []`), system prompts are skipped (`history = []`), and KV/RAG preambles are disabled. This isolates single-turn latency and `tok/s` benchmarks across nodes.

### Compute Node Selection

The `/api/nodes` endpoint returns the available LLM targets:

| Node ID | Label | Role |
|---------|-------|------|
| `auto` | Auto | Tier classifier decides |
| `orin-nano` | Nano (3B) | Fast triage / simple queries |
| `z170n` | 1080 Ti (7B) | Mid-tier reasoning |
| `agx-orin` | AGX Orin (35B) | Heavy reasoning |
| `agx-orin-think` | AGX Think | Strategist / deep analysis |

Selecting a specific node bypasses `classify_tier()` and routes directly to the target `llama-server` endpoint. The `_needs_strategist()` function auto-escalates to the 35B model when prompts exceed 600 characters, contain trigger keywords (`architect`, `refactor`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`), or include explicit tags like `@32b`, `@35b`, `@strategist`, or `@think`.

Custom LLM endpoints are supported via `EXTRA_LLM_NODES` JSON in `.env`, parsed by `get_extra_llm_nodes()` in `config.py`. Each entry supports `id`, `label`, `url`, `model`, `api_key`, and `max_tokens`.

### Visual Themes

Each mode drives a distinct CSS theme via `document.body.dataset.mode`:

- **Agent:** Static Gold (`#d4af37`) accent.
- **Brainstorm:** Cyan (`#00f0ff`) + Neon Purple (`#b829ff`) sinusoidal `@property` conic-gradient border chaser.
- **Raw:** Emerald (`#10b981`) + Deep Forest Green (`#064e3b`) sinusoidal border chaser.

### Wizards & Profiles

The sidebar exposes **Profile**, **Wizards**, **Projects**, and **Digest** buttons. Wizards are modal-driven workflows (e.g., `provision_pi_netboot.py`) that accept structured parameters — hostname, MAC address, architecture, inventory group — and execute multi-step provisioning (PXE staging, Pi-hole DHCP reservation, Ansible inventory enrollment). The `WORKFLOW_SPEC` dictionary defines each wizard's fields, validation rules, and category.

### FSM Turn Lifecycle

The `harness_fsm.py` module orchestrates each turn via a `TurnState` dataclass tracking `task_id`, `op_mode`, `node_sel`, `gate`, `history`, `tools_ran`, `ctx_used`, `tps`, and `reply`. The `_phase_plan()` function resolves the capability gate and pending actions, while `_commit_turn()` persists history, appends action receipts, and returns telemetry metadata (tokens-per-second, context usage percentage, elapsed time).

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/api/chat` | POST | Main chat dispatch (mode + node) |
| `/api/nodes` | GET | List available LLM targets |
| `/api/ui/versions` | GET | Live Git commit hash + subject |
| `/api/threads` | GET/POST | Thread history CRUD |

The FastAPI app serves static files from `static/` and proxies LLM requests to backend `llama-server` instances at `ROUTER_URL`, `Z170N_LLM_URL`, and `ORIN_LLM_URL`.

### Frontend Assets

- `index.html` — App shell with sidebar, HUD header, workspace tabs, and modal containers.
- `app.js` — Tab switching, mode/node persistence, chat streaming, pull-to-refresh on Machines tab.
- `raphael.css` — Mode-aware CSS custom properties, border chaser animations, responsive layout.
- `wizard_modal.css` — Wizard and profile modal styling.
- `ui_version.js` — Live commit badge (`#liveCommitBadge`) and settings snapshot rollback.

### Key Integration Points

The `ChatReq` model accepts `target_node` and `mode` fields. The `_get_active_llm()` function resolves the node selection to a concrete endpoint. History is managed per-thread via `append_history()` with auto-title generation from the first user message. The `pack_history_for_ctx()` function from `history_budget.py` trims context to fit within the active model's `ctx_limit` (default 8192 tokens).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FSM** | Finite State Machine — a model of computation that moves through discrete states based on inputs; here used to orchestrate each chat turn through phases (plan → execute → commit). |
| **KV** | Key-Value — refers to the KV cache in transformer models, a memory of previously computed attention keys/values that speeds up inference; "four-zone KV prompt prefixes" are structured prompt segments optimized for cache reuse. |
| **PXE** | Preboot Execution Environment — a protocol allowing machines to boot from a network rather than local storage; used here for netboot-provisioning new nodes. |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched and injected into the prompt before the LLM generates a response, grounding answers in factual data. |
| **TTL** | Time-To-Live — not directly used

---
*Curated by Raphael from Git + RAG on 2026-12-22 06:50 AM EST.*
