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

In **agent** mode, the harness runs `evaluate_capability_gate()` to classify the user's intent (`REASONING`, `ACTION_AVAILABLE`, etc.), loads the full tool catalog from `REGISTRY`, applies four-zone KV prompt prefixes via `apply_four_zone_prefix()`, and enforces staging/approval gates (`STAGED_PATCH`, `STAGED_TOOL`). Mutating actions require explicit confirmation — the operator must include one of the confirmation words (`yes`, `confirm`, `proceed`, `go ahead`, `do it`, `execute`, `approved`, `@force`) before the harness executes.

In **brainstorm** mode, the capability gate is bypassed entirely (`gate = {"intent": "REASONING", "matched_tools": [], "mutating": False}`). All cluster tools are disabled. A lightweight conversational system prompt focuses on architecture, trade-offs, and conceptual clarity without unprompted code dumps.

In **raw** mode, conversation history is cleared (`llm_saved = []`), system prompts are skipped (`history = []`), and KV/RAG preambles are disabled. This isolates single-turn latency and `tok/s` benchmarks across nodes.

### Compute Node Selection

The `target_node` parameter routes requests to specific `llama-server` endpoints:

| Node ID | Label | Role |
|---------|-------|------|
| `auto` | Auto | Tier classifier decides |
| `orin-nano` | Nano (3B) | Lightweight triage |
| `z170n` | 1080 Ti (7B) | Mid-tier reasoning |
| `agx-orin` | AGX Orin (35B) | Heavy reasoning |
| `agx-orin-think` | AGX Think | Strategist/deep-think |

Selecting a specific node bypasses `classify_tier()` and routes directly to the target endpoint (`ROUTER_URL`, `Z170N_LLM_URL`, or `ORIN_LLM_URL`). Custom endpoints can be added via `EXTRA_LLM_NODES` JSON in `.env`, parsed by `get_extra_llm_nodes()` in `config.py`.

### Strategist Routing

The `_needs_strategist()` function escalates prompts to the heavier model when: the prompt contains `@32b`, `@35b`, `@strategist`, or `@think`; the prompt length ≥ 601 characters; or trigger keywords appear (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd`). Direct `@14b` or `@tactician` mentions suppress strategist escalation.

### Visual Themes

Each mode drives a distinct CSS theme via `document.body.dataset.mode`:

- **Agent:** Static gold (`#d4af37`).
- **Brainstorm:** Cyan (`#00f0ff`) + neon purple (`#b829ff`) sinusoidal conic-gradient border chaser.
- **Raw:** Emerald (`#10b981`) + deep forest green (`#064e3b`) sinusoidal border chaser.

### Wizards & Profiles

The sidebar exposes **Profile**, **Wizards**, **Projects**, and **Digest** buttons. The Wizard system uses `WORKFLOW_SPEC` dictionaries (e.g., `provision_pi_netboot`) that define fields, categories, and a `run(params)` entry point. Each wizard validates inputs (hostname, MAC address, IP), checks for conflicts against `inventory.ini`, and orchestrates multi-step provisioning via SSH to the PXE host.

## 3. Deployment & Wiring

### Turn State Machine

The `harness_fsm.py` module implements a finite state machine via the `TurnState` dataclass. Key fields include `op_mode`, `node_sel`, `gate`, `history`, `tools_ran`, `ctx_used`, and `tps`. The `_phase_plan()` function reads thread history, resolves pending actions, and determines whether to invoke the capability gate or bypass it based on mode. The `_commit_turn()` function persists the conversation, appends tool receipts, and emits telemetry (tokens-per-second, context usage percentage, elapsed time).

### API Endpoints

- `GET /api/nodes` — returns the full node list (built-in + custom from `config.py`).
- `GET /api/ui/versions` — returns live Git commit hash and subject for the `#liveCommitBadge`.
- Chat endpoint accepts `ChatReq` with `target_node` and `mode` fields.

### Frontend Wiring

The `index.html` shell loads `raphael.css`, `profiles.css`, and `wizard_modal.css`. The HUD header displays the core orb status, active thread title, and live commit pill. The sidebar (`#threadSidebar`) provides thread navigation, daemon status (`#daemonsPanelBox`), and workspace tool buttons. The `Machines` tab uses a pull-down refresh banner (`#machinesPullHint`) with `overscroll-behavior-y: contain` to prevent browser reloads on swipe. The `Metrics` tab initializes node channels and 1 Hz telemetry via `toggleScopePanel()` on open.

### PWA Support

The app ships a `manifest.json` and `icon-192.png` for installable PWA behavior (`apple-mobile-web-app-capable`, `black-translucent` status bar).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **PWA** | Progressive Web App — a website installable to the home screen with offline-capable shell behavior. |
| **KV** | Key-Value — refers to the KV cache in transformer inference; "four-zone KV prompt prefixes" are structured prompt segments optimized for cache reuse. |
| **RAG** | Retrieval-Augmented Generation — injecting external knowledge into the prompt before LLM inference. |
| **PXE** | Preboot Execution Environment — network boot protocol used to provision bare-metal nodes without local media. |
| **TTLA** | Three-Letter Acronym (used here as "TLA" — Three-Letter Acronym). |
| **FSM** | Finite State Machine — a computational model with discrete states and transitions; here used to track each chat turn's lifecycle. |
| **MAC** | Media Access Control — unique hardware address assigned to network interfaces. |
| **HUD** | Heads-Up Display — the persistent overlay header showing status, thread title, and commit info. |
| **tok/s** | Tokens

---
*Curated by Raphael from Git + RAG on 2026-12-22 04:52 AM EST.*
