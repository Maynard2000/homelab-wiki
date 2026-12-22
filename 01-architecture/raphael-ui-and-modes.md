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

**Agent mode** (default) runs `evaluate_capability_gate()` against the user prompt, loads the full tool catalog (`REGISTRY`), applies four-zone KV prompt prefixes, and enforces staging/approval gates (`STAGED_PATCH`, `STAGED_TOOL`). When a mutating tool is matched and the user hasn't confirmed (via keywords like `yes`, `confirm`, `proceed`, `@force`), the harness pauses and presents the proposed action for approval.

**Brainstorm mode** disables `evaluate_capability_gate()` and all cluster tools, applying a lightweight conversational system prompt focused on architecture, trade-offs, and conceptual clarity without unprompted code dumps.

**Raw mode** clears conversation history (`llm_saved = []`), skips system prompts (`history = []`), and disables KV/RAG preambles so single-turn latency and `tok/s` benchmarks across nodes are isolated.

### Compute Node Selection

The `target_node` parameter routes requests to specific `llama-server` endpoints:

| Node ID | Label | Role |
|---------|-------|------|
| `auto` | Auto | Tier classifier decides |
| `orin-nano` | Nano (3B) | Fast triage / simple queries |
| `z170n` | 1080 Ti (7B) | Mid-tier reasoning |
| `agx-orin` | AGX Orin (35B) | Heavy reasoning |
| `agx-orin-think` | AGX Think | Strategist / deep analysis |

Selecting a specific node bypasses `orin-nano` tier triage (`classify_tier()`) and routes directly to the target endpoint. The strategist heuristic (`_needs_strategist()`) auto-selects the 35B node when prompts exceed 601 characters or contain trigger words like "architect", "refactor", "root cause", "ansible", or "playbook".

Custom LLM endpoints are supported via `get_extra_llm_nodes()` in `config.py`, parsing `EXTRA_LLM_NODES` JSON from `.env` with fields for `id`, `label`, `url`, `model`, `api_key`, and `max_tokens`.

### Visual Themes

Each mode drives a distinct CSS theme via `document.body.dataset.mode`:

- **Agent:** Static Gold (`#d4af37`)
- **Brainstorm:** Cyan (`#00f0ff`) + Neon Purple (`#b829ff`) sinusoidal conic-gradient border chaser
- **Raw:** Emerald (`#10b981`) + Deep Forest Green (`#064e3b`) sinusoidal border chaser

### Wizards & Profiles

The sidebar exposes **Wizards** (via `openWizardModal()`) and **Profiles** (via `openProfileModal()`) buttons. Wizards are workflow-driven provisioning tools — for example, `provision_pi_netboot.py` defines a `WORKFLOW_SPEC` with fields for hostname, architecture, MAC address, IP reservation, and Ansible inventory group. The wizard auto-detects plugged-in hardware, AI-fills naming conventions, reserves Pi-hole DHCP leases, stages PXE OS images, and auto-enrolls upon boot.

## 3. Deployment & Wiring

### Backend FSM (`harness_fsm.py`)

The `TurnState` dataclass tracks per-request state: `task_id`, `op_mode`, `node_sel`, `gate` evaluation results, `history`, `active_client`, context usage, and telemetry (`tps`, `ctx_used`). The `_phase_plan()` function branches on `op_mode`:

- `brainstorm`/`raw` → gate is forced to `{"intent": "REASONING", "matched_tools": [], "mutating": False}`
- `agent` → checks for pending actions (confirmation flow) or runs `evaluate_capability_gate()`

The `_commit_turn()` function finalizes each turn: it strips JSON blocks from replies, appends action receipts, persists history via `append_history()`, and returns a payload with `done`, `reply`, `meta` (tool chain, tok/s, context usage), and `metrics`.

### API Endpoints

| Endpoint | Purpose |
|----------|---------|
| `GET /api/nodes` | Lists available LLM nodes (built-in + custom) |
| `GET /api/ui/versions` | Returns live Git commit hash + subject |

### Frontend Wiring

The `index.html` loads `raphael.css`, `profiles.css`, and `wizard_modal.css`. The HUD header displays a live commit badge (`#liveCommitBadge`), core status orb (`#coreOrb`), and the active thread title. The sidebar contains thread management (`createNewThread()`), workspace tools (Profile, Wizards, Projects, Digest), and a background daemons panel.

The `Machines` tab uses a pull-to-refresh banner (`#machinesPullHint`) with `overscroll-behavior-y: contain` to prevent browser reloads on swipe. The `Metrics` tab initializes node channels and 1 Hz telemetry immediately upon opening via `toggleScopePanel()`.

### PWA Support

The app ships with a `manifest.json`, `icon-192.png` for Apple touch icons, and meta tags for standalone display mode (`apple-mobile-web-app-capable: yes`, `black-translucent` status bar style).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FSM** | Finite State Machine — a computational model that processes inputs through defined states and transitions. Here, `harness_fsm.py` manages each chat turn through plan → execute → commit phases. |
| **KV** | Key-Value — in this context, KV prompt prefixes are structured prompt zones (system context, tool definitions, history, user query) applied before sending to the LLM. |
| **PWA** | Progressive Web App — a web application that installs like a native app via a manifest, service worker, and HTTPS. Raphael's control plane uses PWA meta tags for mobile home-screen installation. |
| **PXE** | Preboot Execution Environment — a protocol for booting machines over the network. The netboot wizard stages PXE images so new nodes boot and enroll automatically. |
| **RAG** | Retrieval-Augmented Generation — a technique that injects relevant documents into the LLM prompt to ground responses in factual data. Raw mode disables RAG preambles for clean benchmarks. |
| **TTL / TLA** | Three-Letter Acronym — shorthand abbreviations like FSM, PXE, RAG used

---
*Curated by Raphael from Git + RAG on 2026-12-22 02:49 AM EST.*
