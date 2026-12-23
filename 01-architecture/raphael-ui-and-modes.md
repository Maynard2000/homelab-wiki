# Raphael Web Control Plane: Modes (Agent, Brainstorm, Raw) & Wizards

## 1. Purpose & Architecture

The [Raphael](/glossary#raphael) Control Plane is the primary web interface for the homelab AI harness. It decouples **compute node selection** (which [LLM](/06-learning/how-rag-works) handles the request) from **operating behavior** (how the harness processes that request). This separation lets the operator switch between autonomous tool execution, conversational ideation, and stateless benchmarking without reconfiguring infrastructure.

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

**Agent (default):** Runs `evaluate_capability_gate()` from `capability_gate.py`, loads the full tool catalog (`REGISTRY` from `tools.py`), applies four-zone KV prompt prefixes via `kv_prompt_bridge.py`, and enforces staging/approval gates (`STAGED_PATCH`, `STAGED_TOOL`). Mutating tool calls require explicit confirmation words (`yes`, `confirm`, `proceed`, `@force`, etc.) before execution.

**Brainstorm:** Bypasses the capability gate entirely — the gate dict is hardcoded to `{"intent": "REASONING", "matched_tools": [], "mutating": False}`. All cluster tools are disabled. A lightweight conversational system prompt focuses on architecture, trade-offs, and conceptual clarity without unprompted code dumps.

**Raw (Stateless Benchmark):** Clears conversation history (`llm_saved = []`), skips system prompts (`history = []`), and disables KV/RAG preambles so single-turn latency and `tok/s` benchmarks across nodes are isolated.

### Compute Node Routing

The `target_node` parameter selects which LLM backend handles inference:

| Node ID | Label | Role |
|---------|-------|------|
| `auto` | Auto | Tier classifier decides |
| `orin-nano` | Nano (3B) | Fast triage / simple queries |
| `z170n` | 1080 Ti (7B) | Mid-tier reasoning |
| `agx-orin` | AGX Orin (35B) | Heavy reasoning |
| `agx-orin-think` | AGX Think | Strategist / deep analysis |

Selecting a specific node bypasses `classify_tier()` and routes directly to the target `llama-server` endpoint (`ROUTER_URL`, `Z170N_LLM_URL`, or `ORIN_LLM_URL`). Custom endpoints are supported via `EXTRA_LLM_NODES` JSON in `.env`, parsed by `get_extra_llm_nodes()` in `config.py`.

### Strategist Routing

The `_needs_strategist()` function escalates prompts to the larger model when: the prompt contains `@32b`, `@35b`, `@strategist`, or `@think` tags; the prompt length ≥ 601 characters; or trigger keywords appear (`architect`, `refactor`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`, etc.). Tags `@14b` and `@tactician` explicitly prevent escalation.

### Visual Themes

Each mode drives a distinct CSS theme via `document.body.dataset.mode`:

- **Agent:** Static Gold (`#d4af37`)
- **Brainstorm:** Cyan (`#00f0ff`) + Neon Purple (`#b829ff`) conic-gradient border chaser
- **Raw:** Emerald (`#10b981`) + Deep Forest Green (`#064e3b`) border chaser

### Wizards & Profiles

The sidebar exposes **Profile**, **Wizards**, **Projects**, and **Digest** buttons. The Wizard system uses `WORKFLOW_SPEC` dictionaries (e.g., `provision_pi_netboot.py`) that define structured multi-step forms with fields, validation, and AI-assisted pre-fill. Each wizard specifies `category`, `fields` (with types `text`, `select`), and a `run(params)` function that executes the provisioning logic.

## 3. Deployment & Wiring

### Turn State Machine

The `harness_fsm.py` module implements a finite state machine via `TurnState` dataclass. Each chat turn carries: `task_id`, `thread_id`, `op_mode`, `node_sel`, `gate` dict, `history`, `active_ctx_limit` (default 8192), telemetry (`tps`, `ctx_used`), and `tools_ran`. The `_phase_plan()` function reads thread history, resolves pending actions, and determines whether to invoke tools or respond directly.

### API Endpoints

- `GET /api/nodes` — returns the full node list (static + dynamic from `EXTRA_LLM_NODES`)
- `GET /api/ui/versions` — returns live Git commit hash and subject for the `#liveCommitBadge`

### Thread Persistence

Threads are managed via a read/write store with `resolve_thread()`, `append_history()`, and `set_pending_action()`. The sidebar lists active memory threads under "ACTIVE MEMORY THREADS" with a "+ New Directive" button. Thread titles auto-generate from the first user message via `auto_title_from`.

### Frontend Assets

| File | Purpose |
|------|---------|
| `index.html` | App shell, sidebar, HUD header, tabs |
| `raphael.css` | Mode themes, layout, animations |
| `app.js` | Tab switching, mode/node persistence |
| `wizard_modal.css` | Wizard form styling |
| `profiles.css` | Profile modal styling |
| `ui_version.js` | Commit badge, snapshot rollback |

The app is PWA-ready with `manifest.json`, apple-touch-icon, and `viewport-fit=cover` for mobile. The `overscroll-behavior-y: contain` property prevents browser page reloads on swipe in the Machines tab.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **PWA** | Progressive Web App — a web application that installs like a native app via a manifest and service worker |
| **KV** | Key-Value — refers to the KV cache in transformer inference; also "four-zone KV prompt prefixes" structures the system prompt into sections |
| **RAG** | Retrieval-Augmented Generation — injecting external knowledge into the LLM context before generation |
| **FSM** | Finite State Machine — a computational model with defined states and transitions; here it governs each chat turn's lifecycle |
| **TTL** | Time-To-Live — not directly used here, but relevant to cache eviction in `localStorage` |
| **HUD** | Heads-Up Display — the persistent header bar showing status, commit hash, and controls |
| **CSS** | Cascading Style Sheets — the styling language driving mode-specific visual themes |
| **API** | Application Programming Interface — the HTTP endpoints (`/api/nodes`, `/api/ui/versions`) the frontend calls |
| **PXE** | Preboot Execution Environment — network booting protocol used by the netboot provisioning wizard |
| **MAC** | Media Access Control — hardware address used to identify devices

---
*Curated by Raphael from Git + RAG on 2026-12-22 09:28 PM EST.*
