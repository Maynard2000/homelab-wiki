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

**Agent (Default):** Runs `evaluate_capability_gate()` against the user prompt and prior conversation context. If the gate detects a mutating action (`ACTION_AVAILABLE` + `mutating: true`), the harness enforces a staging/approval flow — the operator must reply with a confirmation word (`yes`, `confirm`, `proceed`, `execute`, `@force`, etc.) before the tool executes. The full tool catalog (`REGISTRY`) is loaded, four-zone KV prompt prefixes are applied, and conversation history is persisted across turns.

**Brainstorm:** Disables `evaluate_capability_gate()` entirely and forces `gate = {"intent": "REASONING", "matched_tools": [], "mutating": False}`. All cluster tools are stripped. The system prompt shifts to a lightweight conversational style focused on architecture, trade-offs, and conceptual clarity — no unprompted code dumps. History is still persisted so multi-turn ideation works.

**Raw (Stateless Benchmark):** Clears conversation history (`llm_saved = []`), skips system prompts (`history = []`), and disables KV/RAG preambles. This isolates single-turn latency and `tok/s` benchmarks across nodes. The `TurnState` dataclass in `harness_fsm.py` tracks `tps`, `ctx_used`, and `ctx_limit` for every turn, making Raw mode the canonical benchmarking path.

### Compute Node Routing

The `target_node` parameter bypasses the automatic tier classifier (`classify_tier()`) when set to a specific node. Available nodes are served by `GET /api/nodes`:

| Node ID | Label | Role |
|---------|-------|------|
| `auto` | Auto | Tier classifier decides |
| `orin-nano` | Nano (3B) | Fast triage / simple queries |
| `z170n` | 1080 Ti (7B) | Mid-tier general purpose |
| `agx-orin` | AGX Orin (35B) | Heavy reasoning |
| `agx-orin-think` | AGX Think | Strategist / deep analysis |

Custom endpoints are supported via `EXTRA_LLM_NODES` JSON in `.env`, parsed by `get_extra_llm_nodes()` in `config.py`. Each entry supplies `id`, `label`, `url`, `model`, `api_key`, and `max_tokens`.

### Strategist Routing (`_needs_strategist`)

The function `_needs_strategist()` in `web.py` decides whether to escalate to the 35B model. It returns `True` when the prompt contains `@32b`, `@35b`, `@strategist`, `@think`, exceeds 600 characters, or includes trigger keywords: `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd`. Explicit `@14b` or `@tactician` tags suppress escalation.

### Visual Themes

Each mode drives a distinct CSS theme via `document.body.dataset.mode`:

- **Agent:** Static gold (`#d4af37`) accent.
- **Brainstorm:** Cyan (`#00f0ff`) + neon purple (`#b829ff`) sinusoidal conic-gradient border chaser.
- **Raw:** Emerald (`#10b981`) + deep forest green (`#064e3b`) sinusoidal border chaser.

### Wizards & Profiles

The sidebar exposes **Profile**, **Wizards**, **Projects**, and **Digest** buttons. The Wizard system uses `WORKFLOW_SPEC` dictionaries (e.g., `provision_pi_netboot.py`) that define structured forms with typed fields, validation, and a `run(params)` entry point. The Universal Node Netboot Wizard, for example, auto-detects hardware, AI-fills naming conventions, reserves Pi-hole DHCP leases, stages PXE OS images, and auto-enrolls upon boot — all through a single guided flow.

## 3. Deployment & Wiring

### Ports & Endpoints

The [FastAPI](/06-learning/how-rag-works) app exposes:

- `POST /api/chat` — main chat endpoint accepting `ChatReq` with `message`, `mode`, `target_node`, and `thread_id`.
- `GET /api/nodes` — returns the dynamic node list including custom endpoints.
- `GET /api/ui/versions` — returns live Git commit metadata (`head` field via `git log -1 --format=%h · %s`).

### Frontend Assets

Static files are served from `~/lab-runner/static/`:

- `index.html` — PWA shell with `manifest.json`, apple-touch-icon, and `viewport-fit=cover`.
- `raphael.css` — core styles including mode themes, `.mode-strip`, `.input-dock`, and workspace tab layout.
- `wizard_modal.css` — wizard form styling.
- `profiles.css` — profile modal styling.
- `app.js` — client-side logic for tab switching, node/mode persistence, and chat streaming.
- `ui_version.js` — renders the `#liveCommitBadge` pill and settings snapshot menu.

### Pull-to-Refresh & Telemetry

The Machines tab uses a touch/click pull-down refresh banner (`#machinesPullHint`) with `overscroll-behavior-y: contain` to prevent browser page reloads on swipe. The Metrics tab initializes node channels and 1 Hz telemetry immediately upon opening via `toggleScopePanel(tab === 'metrics')`.

### Turn Lifecycle

Each chat request creates a `TurnState` dataclass (`harness_fsm.py`) tracking `task_id`, `op_mode`, `node_sel`, `gate`, `history`, `tools_ran`, `consecutive_errors`, `ctx_used`, `tps`, and `reply`. The `_commit_turn()` function finalizes the turn by appending history, computing telemetry metadata, and optionally pushing async notifications.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **PWA** | Progressive Web App — a web application that installs to the home screen and works offline-capable via a manifest and service worker. |
| **KV** | Key-Value — refers to the KV cache in transformer models; "KV prompt prefixes" are structured prompt zones that prime the model's cached context. |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched and injected into the prompt so the LLM can ground its answers. |
| **PXE** | Pre

---
*Curated by Raphael from Git + RAG on 2026-12-21 02:14 PM EST.*
