# Raphael Web Control Plane: Modes (Agent, Brainstorm, Raw) & Wizards

## 1. Purpose & Architecture

The [Raphael](/glossary#raphael) [Control Plane](/glossary#control-plane) is the primary web interface for the homelab AI harness. It decouples **compute node selection** (which [LLM](/06-learning/how-rag-works) handles the request) from **operating behavior** (how the harness processes that request). This separation lets the operator switch between autonomous tool execution, conversational ideation, and stateless benchmarking without reconfiguring infrastructure.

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

In **agent** mode, `evaluate_capability_gate()` inspects the incoming prompt, determines intent (`REASONING`, `ACTION_AVAILABLE`, etc.), and loads the full tool catalog from `REGISTRY`. Mutating actions require explicit confirmation via keywords (`yes`, `confirm`, `proceed`, `@force`, etc.) before execution. The harness applies four-zone KV prompt prefixes and enforces staging/approval gates (`STAGED_PATCH`, `STAGED_TOOL`).

In **brainstorm** mode, the capability gate is bypassed entirely — the gate dict is hardcoded to `{"intent": "REASONING", "matched_tools": [], "mutating": False}`. All cluster tools are disabled. A lightweight conversational system prompt focuses on architecture, trade-offs, and conceptual clarity without unprompted code dumps.

In **raw** mode, conversation history is cleared (`llm_saved = []`), system prompts are skipped (`history = []`), and KV/RAG preambles are disabled. This isolates single-turn latency and `tok/s` benchmarks across nodes.

### Compute Node Selection

The `target_node` parameter routes requests to specific `llama-server` endpoints. Selecting a node bypasses the `orin-nano` tier triage (`classify_tier()`) and routes directly to the target endpoint.

| Node ID | Label | Role |
|---------|-------|------|
| `auto` | Auto | Tier classifier decides |
| `orin-nano` | Nano (3B) | Fast/lightweight tasks |
| `z170n` | 1080 Ti (7B) | Mid-tier reasoning |
| `agx-orin` | AGX Orin (35B) | Heavy reasoning |
| `agx-orin-think` | AGX Think | Extended chain-of-thought |

Custom endpoints can be added via `EXTRA_LLM_NODES` JSON in `.env`, parsed by `get_extra_llm_nodes()` in `config.py`. The `GET /api/nodes` endpoint returns the full node list dynamically.

### Strategist Routing

The `_needs_strategist()` function determines whether a prompt should route to a larger model. Triggers include: explicit `@32b`/`@35b`/`@strategist`/`@think` tags, prompts ≥ 601 characters, or keywords like `architect`, `refactor`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`. The `@14b` and `@tactician` tags explicitly opt out.

### Visual Themes

Each mode drives a distinct CSS theme via `document.body.dataset.mode`:

- **Agent:** Static gold (`#d4af37`).
- **Brainstorm:** Cyan (`#00f0ff`) + neon purple (`#b829ff`) sinusoidal conic-gradient border chaser.
- **Raw:** Emerald (`#10b981`) + deep forest green (`#064e3b`) border chaser.

### Wizards & Profiles

The sidebar exposes **Profile**, **Wizards**, **Projects**, and **Digest** buttons. The Wizard system uses `WORKFLOW_SPEC` dictionaries (e.g., `provision_pi_netboot.py`) that define structured multi-step forms with typed fields, validation, and an `run(params)` entry point. The Universal Node Netboot Wizard auto-detects hardware, AI-fills naming/IP conventions, reserves Pi-hole DHCP leases, stages PXE OS images, and auto-enrolls upon boot.

### FSM & Turn Lifecycle

The `harness_fsm.py` module implements a finite state machine via `TurnState` dataclass. Each turn tracks: `task_id`, `op_mode`, `node_sel`, `gate` evaluation results, `tools_ran`, `ctx_used`, `tps`, and `reply`. The `_phase_plan()` function branches on `op_mode` — brainstorm/raw skip tool evaluation, while agent mode checks for pending actions and confirmation state before proceeding.

## 3. Deployment & Wiring

### Ports & Endpoints

The FastAPI app exposes key API routes:

- `GET /api/nodes` — returns available LLM node list.
- `GET /api/ui/versions` — returns live Git commit hash and subject for the `#liveCommitBadge`.
- Chat endpoint accepts `ChatReq` with `target_node` and `mode` fields.

### Frontend Assets

Static files are served from `/static/` with cache-busting query strings (`raphael.css?v=9`, `wizard_modal.css?v=2`). The app is PWA-capable with `manifest.json`, `icon-192.png`, and Apple mobile web app meta tags.

### Thread Sidebar

The sidebar (`#threadSidebar`) provides multi-thread directive management with `createNewThread()`, homelab links, background daemon panels (`#daemonsPanelBox`), and active memory thread listings. On mobile (≤768px), the sidebar auto-closes when opening modals.

### Metrics Tab

Opening the Metrics tab triggers `toggleScopePanel(tab === 'metrics')`, which initializes node channels and 1 Hz telemetry immediately. The Machines tab uses a pull-to-refresh banner (`#machinesPullHint`) with `overscroll-behavior-y: contain` to prevent browser page reloads on swipe.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **PWA** | Progressive Web App — a web application that installs like a native app via a manifest and service worker. |
| **PXE** | Preboot Execution Environment — network booting protocol that lets machines load an OS without a local disk. |
| **KV** | Key-Value — in this context, KV prompt prefixes that inject structured context zones into the LLM prompt. |
| **RAG** | Retrieval-Augmented Generation — technique that fetches relevant documents to ground LLM responses. |
| **FSM** | Finite State Machine — a computational model that transitions through defined states based on inputs. |
| **TTL** | Time-To-Live — not used here, but commonly a duration after which data expires. |
| **HUD** | Head-Up Display — the persistent header bar showing core status, commit badge, and controls. |
| **`REGISTRY`** | The Python dictionary of all available tools the agent can invoke during a turn. |
| **`TurnState`** | A dataclass tracking all mutable state for a single conversation turn (mode, node, tools, metrics

---
*Curated by Raphael from Git + RAG on 2026-12-22 03:28 AM EST.*
