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

**Agent (default):** Runs `evaluate_capability_gate()` to classify intent (`REASONING`, `ACTION_AVAILABLE`, etc.), loads the full tool catalog (`REGISTRY`), applies four-zone KV prompt prefixes via `apply_four_zone_prefix()`, and enforces staging/approval gates (`STAGED_PATCH`, `STAGED_TOOL`). Mutating tool calls require explicit confirmation words (`yes`, `confirm`, `proceed`, `@force`, etc.) before execution.

**Brainstorm:** Bypasses the capability gate entirely — `gate` is hardcoded to `{"intent": "REASONING", "matched_tools": [], "mutating": False}`. All cluster tools are disabled. A lightweight conversational system prompt focuses on architecture, trade-offs, and conceptual clarity without unprompted code dumps.

**Raw (Stateless Benchmark):** Clears conversation history (`llm_saved = []`), skips system prompts (`history = []`), and disables KV/RAG preambles so single-turn latency and `tok/s` benchmarks across nodes are isolated.

### Compute Node Routing

The `/api/nodes` endpoint returns the available LLM targets:

| Node ID | Label | Role |
|---------|-------|------|
| `auto` | Auto | Tier classifier decides |
| `orin-nano` | Nano (3B) | Fast triage / simple queries |
| `z170n` | 1080 Ti (7B) | Mid-tier reasoning |
| `agx-orin` | AGX Orin (35B) | Heavy reasoning |
| `agx-orin-think` | AGX Think | Strategist / deep analysis |

Selecting a specific node bypasses `classify_tier()` and routes directly to the target `llama-server` endpoint. The `_needs_strategist()` function auto-escalates to the 35B model when prompts exceed 600 characters, contain keywords like `architect`, `refactor`, `diagnose`, or `playbook`, or include explicit tags (`@32b`, `@strategist`, `@think`).

Custom LLM endpoints are supported via `EXTRA_LLM_NODES` JSON in `.env`, parsed by `get_extra_llm_nodes()` in `config.py`.

### Visual Themes

Each mode drives a distinct CSS theme via `document.body.dataset.mode`:

- **Agent:** Static Gold (`#d4af37`) accent.
- **Brainstorm:** Cyan (`#00f0ff`) + Neon Purple (`#b829ff`) sinusoidal conic-gradient border chaser.
- **Raw:** Emerald (`#10b981`) + Deep Forest Green (`#064e3b`) sinusoidal border chaser.

### Wizards & Profiles

The sidebar exposes **Wizards** (`openWizardModal()`) and **Profiles** (`openProfileModal()`) buttons. Wizards are workflow-driven provisioning tools (e.g., `provision_pi_netboot.py`) with structured field definitions, hardware auto-detection, and AI-assisted pre-fill. Profiles allow the operator to save and switch between persona/system-prompt configurations.

### FSM Turn Lifecycle

The `harness_fsm.py` module manages each turn via a `TurnState` dataclass tracking `task_id`, `op_mode`, `node_sel`, `gate`, `history`, `tools_ran`, `ctx_used`, and `tps`. The `_phase_plan()` function branches on mode: brainstorm/raw skip capability evaluation, while agent mode checks for pending actions and confirmation state before proceeding.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/api/chat` | POST | Main chat (accepts `mode`, `target_node`) |
| `/api/nodes` | GET | List available LLM nodes |
| `/api/ui/versions` | GET | Live git commit metadata |

### Frontend Assets

- `static/index.html` — SPA shell with sidebar, HUD header, control strip, and tab workspace.
- `static/app.js` — Tab switching, mode/node persistence, chat streaming.
- `static/raphael.css` — Mode-driven custom properties, layout, animations.
- `static/wizard_modal.css` — Wizard modal styling.
- `static/profiles.css` — Profile selector styling.

### Key Files

| File | Role |
|------|------|
| `web.py` | FastAPI backend, mode routing |
| `harness_fsm.py` | Turn state machine |
| `capability_gate.py` | Intent classification |
| `config.py` | Node definitions, `EXTRA_LLM_NODES` |
| `ui_versions.py` | Git commit badge API |

### Pull-to-Refresh & Telemetry

The Machines tab uses a touch/click pull-down refresh banner (`#machinesPullHint`) with `overscroll-behavior-y: contain` to prevent browser reloads. The Metrics tab initializes node channels and 1 Hz telemetry immediately upon opening via `toggleScopePanel()`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **SPA** | Single-Page Application — a web app that loads one HTML page and dynamically updates content without full reloads. |
| **KV** | Key-Value — in this context, refers to KV cache in LLM inference (stored attention keys/values) and the four-zone prompt prefix system that structures context. |
| **FSM** | Finite State Machine — a computational model that moves through defined states; here, the turn lifecycle (plan → execute → commit). |
| **RAG** | Retrieval-Augmented Generation — augmenting LLM prompts with relevant documents fetched from a knowledge base. |
| **PXE** | Preboot Execution Environment — network booting protocol used by the netboot provisioning wizard. |
| **TTL** | Time-To-Live — not directly used here, but relevant to cache/session expiry concepts in the control plane. |
| **HUD** | Heads-Up Display — the persistent header bar showing core status, commit badge, and navigation. |
| **`REGISTRY`** | The Python dictionary of all available tools the agent can invoke (shell, file ops, Ansible, etc.). |
| **`localStorage`** | Browser-side key-value storage that persists user preferences (selected node, mode) across sessions. |
| **Conic-gradient** | A CSS gradient that radiates from a center point in a circle — used for the animated border chaser effect

---
*Curated by Raphael from Git + RAG on 2026-12-22 06:22 PM EST.*
