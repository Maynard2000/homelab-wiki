# Raphael Web Control Plane: Modes (Agent, Brainstorm, Raw) & Wizards

## 1. Purpose & Architecture

The [Raphael](/glossary#raphael) Control Plane is the primary web interface for the homelab AI harness. It decouples **compute node selection** (which [LLM](/06-learning/how-rag-works) handles the request) from **operating behavior** (how the harness processes that request). This separation lets the operator switch between autonomous tool execution, conversational ideation, and stateless benchmarking without reconfiguring infrastructure.

The backend is a FastAPI application (`web.py`) that receives chat requests containing two orthogonal parameters:

- **`target_node`** — routes to a specific `llama-server` endpoint or lets the tier classifier decide.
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

**Agent (Default):** Runs `evaluate_capability_gate()` from `capability_gate.py`, loads the full tool catalog (`REGISTRY` from `tools.py`), applies four-zone KV prompt prefixes via `kv_prompt_bridge.py`, and enforces staging/approval gates (`STAGED_PATCH`, `STAGED_TOOL`). Mutating actions require explicit confirmation words (`yes`, `confirm`, `proceed`, `@force`, etc.) before execution.

**Brainstorm:** Bypasses the capability gate entirely — the gate dict is hardcoded to `{"intent": "REASONING", "matched_tools": [], "mutating": False}`. All cluster tools are disabled. A lightweight conversational system prompt focuses on architecture, trade-offs, and conceptual clarity without unprompted code dumps.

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

Selecting a specific node bypasses `classify_tier()` and routes directly to the target `llama-server` endpoint. The `_needs_strategist()` function auto-escalates to the 35B model when prompts exceed 601 characters, contain keywords like `architect`, `refactor`, `diagnose`, or include `@32b`, `@35b`, `@strategist`, `@think` tags.

Custom LLM endpoints are supported via `get_extra_llm_nodes()` in `config.py`, parsing `EXTRA_LLM_NODES` JSON from `.env` with fields: `id`, `label`, `url`, `model`, `api_key`, `max_tokens`.

### Visual Themes

Each mode drives a distinct CSS theme via `document.body.dataset.mode`:

- **Agent:** Static Gold (`#d4af37`)
- **Brainstorm:** Cyan (`#00f0ff`) + Neon Purple (`#b829ff`) sinusoidal conic-gradient border chaser
- **Raw:** Emerald (`#10b981`) + Deep Forest Green (`#064e3b`) sinusoidal border chaser

### Wizards & Profiles

The sidebar exposes **Wizards** (via `openWizardModal()`) and **Profiles** (via `openProfileModal()`) buttons. Wizards are workflow-driven modals — each wizard is defined by a `WORKFLOW_SPEC` dict with `id`, `title`, `category`, `description`, `fields`, and optional `enable_hardware_detect`. The `provision_pi_netboot` wizard, for example, auto-detects plugged-in hardware, AI-fills naming/IP conventions, reserves Pi-hole DHCP leases, stages PXE OS images, and auto-enrolls upon boot. Wizard styles load from `wizard_modal.css`.

### FSM Turn Lifecycle

The `harness_fsm.py` module orchestrates each turn via a `TurnState` dataclass tracking `task_id`, `op_mode`, `node_sel`, `gate`, `history`, `tools_ran`, `ctx_used`, `tps`, and `reply`. The `_phase_plan()` function branches on mode: brainstorm/raw skip gating; agent mode evaluates pending actions and confirmation state before proceeding.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/api/chat` | POST | Main chat dispatch |
| `/api/nodes` | GET | List LLM targets |
| `/api/ui/versions` | GET | Live git commit metadata |

The `ChatReq` model accepts `target_node` and `mode` alongside the message payload. The backend resolves the active LLM via `_get_active_llm()`, which maps node IDs to their respective `ROUTER_URL`, `Z170N_LLM_URL`, or `ORIN_LLM_URL` endpoints.

### Frontend Assets

- `static/index.html` — PWA shell with `manifest.json`, apple-touch-icon, and `viewport-fit=cover`
- `static/raphael.css` — Core styles, mode themes, tab layout
- `static/wizard_modal.css` — Wizard modal styling
- `static/profiles.css` — Profile panel styling
- `static/app.js` — Tab switching, localStorage persistence, node/mode selectors

### Git Commit Badge

The `ui_versions.py` module exposes `head` metadata (`git log -1 --format=%h · %s`) at `/api/ui/versions`. The frontend renders this in `#liveCommitBadge` in the HUD header, giving the operator instant visibility into the deployed harness version.

### Thread Sidebar

The sidebar (`#threadSidebar`) provides: new directive creation, homelab links, workspace/tool buttons (Profile, Wizards, Projects, Digest), background daemon status (`#daemonsPanelBox`), and active memory thread listing (`#threadList`). On mobile (≤768px), the sidebar auto-closes when opening modals.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FSM** | Finite State Machine — a model of computation that moves through discrete states based on inputs; here it governs the turn lifecycle |
| **KV** | Key-Value — refers to the KV cache in transformer inference; "four-zone KV prompt prefixes" are structured prompt segments |
| **PWA** | Progressive Web App — a web app installable to a device's home screen with offline capabilities |
| **PXE** | Preboot Execution Environment — network boot protocol used to provision nodes without local storage |
| **RAG** | Retrieval-Augmented Generation — technique of injecting relevant documents into LLM context |
| **TTLA** | Three-Letter Acronym |
| **HUD** | Head-Up Display — the persistent header bar showing status, commit info, and controls |
| **MAC** | Media Access Control — unique hardware identifier for

---
*Curated by Raphael from Git + RAG on 2026-12-21 01:36 PM EST.*
