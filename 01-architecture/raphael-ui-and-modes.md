# Raphael Web Control Plane: Modes (Agent, Brainstorm, Raw) & Wizards

## 1. Purpose & Architecture

The Raphael Control Plane is the primary web interface for the homelab AI harness. It decouples **compute node selection** (which [LLM](/06-learning/how-rag-works) handles the request) from **operating behavior** (how the harness processes that request). This separation lets the operator switch between autonomous tool execution, conversational ideation, and stateless benchmarking without reconfiguring infrastructure.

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

**Agent (default):** Runs `evaluate_capability_gate()` from `capability_gate.py`, loads the full tool catalog (`REGISTRY` from `tools.py`), applies four-zone KV prompt prefixes via `kv_prompt_bridge.py`, and enforces staging/approval gates (`STAGED_PATCH`, `STAGED_TOOL`). Mutating tool calls require explicit confirmation — the operator must include one of the confirmation words (`yes`, `confirm`, `proceed`, `go ahead`, `do it`, `execute`, `approved`, `@force`) before the harness will execute.

**Brainstorm:** Disables `evaluate_capability_gate()` and all cluster tools, applying a lightweight conversational system prompt focused on architecture, trade-offs, and conceptual clarity without unprompted code dumps. The gate is forced to `{"intent": "REASONING", "matched_tools": [], "mutating": False}`.

**Raw (Stateless Benchmark):** Clears conversation history (`llm_saved = []`), skips system prompts (`history = []`), and disables KV/RAG preambles so single-turn latency and `tok/s` benchmarks across nodes are isolated.

### Compute Node Routing

The `GET /api/nodes` endpoint returns the available LLM targets:

| Node ID | Label | Role |
|---------|-------|------|
| `auto` | Auto | Tier classifier decides |
| `orin-nano` | Nano (3B) | Fast triage / simple queries |
| `z170n` | 1080 Ti (7B) | Mid-tier reasoning |
| `agx-orin` | AGX Orin (35B) | Heavy reasoning |
| `agx-orin-think` | AGX Think | Strategist / deep analysis |

Selecting a specific node bypasses `classify_tier()` and routes directly to the target `llama-server` endpoint (`ROUTER_URL`, `Z170N_LLM_URL`, or `ORIN_LLM_URL`). Custom endpoints can be added via `EXTRA_LLM_NODES` JSON in `.env`, parsed by `get_extra_llm_nodes()` in `config.py`.

### Strategist Escalation

The `_needs_strategist()` function auto-escalates to the 35B model when the prompt contains `@32b`, `@35b`, `@strategist`, `@think`, exceeds 600 characters, or includes trigger keywords (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd`).

### Visual Themes

Each mode drives a distinct CSS theme via `document.body.dataset.mode`:

- **Agent:** Static Gold (`#d4af37`)
- **Brainstorm:** Cyan (`#00f0ff`) + Neon Purple (`#b829ff`) sinusoidal conic-gradient border chaser
- **Raw:** Emerald (`#10b981`) + Deep Forest Green (`#064e3b`) sinusoidal border chaser

### Wizards & Profiles

The sidebar exposes **Profile**, **Wizards**, **Projects**, and **Digest** buttons. Wizards are modal-driven workflows (e.g., `provision_pi_netboot.py`) that define structured field specs (`WORKFLOW_SPEC`) with validation, AI pre-fill, and multi-step execution. Each wizard declares its `id`, `title`, `category`, `fields` (with types, defaults, and required flags), and a `run(params)` function that orchestrates the provisioning pipeline.

## 3. Deployment & Wiring

### FSM Turn Lifecycle

The `harness_fsm.py` module implements a finite state machine via `TurnState` dataclass. Each chat turn flows through phases:

1. **Plan** (`_phase_plan`) — resolves history, evaluates the capability gate, checks for pending actions requiring confirmation.
2. **Execute** — dispatches matched tools from `REGISTRY`, tracks `tools_ran`, `seen_calls`, and `consecutive_errors`.
3. **Commit** (`_commit_turn`) — appends turn messages to thread history, sets pending actions, computes telemetry (`tps`, `ctx_used`, `ctx_limit`), and returns the payload with `done: True`.

### Key Ports & Endpoints

| Endpoint | Purpose |
|----------|---------|
| `POST /chat` | Main chat dispatch (mode + node) |
| `GET /api/nodes` | List available LLM targets |
| `GET /api/ui/versions` | Live Git commit metadata |

### Frontend Assets

- `static/index.html` — PWA shell with `manifest.json`, apple-touch-icon, and `viewport-fit=cover`
- `static/raphael.css` — Core styles, mode themes, `.mode-strip`, `.input-dock`
- `static/wizard_modal.css` — Wizard modal styling
- `static/profiles.css` — Profile panel styles
- `static/app.js` — Tab switching, localStorage persistence, node/mode selectors
- `static/ui_version.js` — Live commit badge (`#liveCommitBadge`) in HUD header

### Thread Sidebar

The sidebar (`#threadSidebar`) provides multi-thread management with `+ New Directive` button, active memory thread list (`#threadList`), background daemon status (`#daemonsPanelBox`), and homelab links (`#homelabLinksBox`). On mobile (≤768px), the sidebar auto-closes when opening modals.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FSM** | Finite State Machine — a computational model that processes inputs through defined states and transitions. Here, it governs each chat turn's lifecycle. |
| **KV** | Key-Value — refers to the KV cache in transformer models; "KV prompt prefixes" are structured prompt zones that prime the model's context window. |
| **PWA** | Progressive Web App — a web application that installs like a native app via a manifest and service worker. |
| **PXE** | Preboot Execution Environment — a protocol for booting machines over the network, used in the netboot provisioning wizard. |
| **RAG** | Retrieval-Augmented Generation — a technique that injects relevant documents into the LLM context before generation. |
| **TTL** | Time-To-Live — not directly used here, but relevant to cache/session expiry concepts in the harness. |
| **HUD** | Heads-Up Display — the persistent header

---
*Curated by Raphael from Git + RAG on 2026-12-22 10:05 PM EST.*
