# Raphael Web Control Plane: Modes (Agent, Brainstorm, Raw) & Wizards

## 1. Purpose & Architecture

The Raphael Control Plane is the primary web interface for the homelab AI harness. It decouples **compute node selection** (which [LLM](/06-learning/how-rag-works) handles the request) from **operating behavior** (how the harness processes that request). This separation lets the operator switch between autonomous tool execution, conversational ideation, and stateless benchmarking without reconfiguring infrastructure.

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

**Agent mode** (default) runs `evaluate_capability_gate()` against the user's prompt, loads the full tool catalog (`REGISTRY`), applies four-zone KV prompt prefixes, and enforces staging/approval gates (`STAGED_PATCH`, `STAGED_TOOL`). Mutating tool calls require explicit confirmation via keywords (`yes`, `confirm`, `proceed`, `@force`, etc.) before execution.

**Brainstorm mode** bypasses the capability gate entirely — the gate is hardcoded to `{"intent": "REASONING", "matched_tools": [], "mutating": False}` — and applies a lightweight conversational system prompt focused on architecture, trade-offs, and conceptual clarity without unprompted code dumps.

**Raw mode** clears conversation history (`llm_saved = []`), skips system prompts (`history = []`), and disables KV/RAG preambles so single-turn latency and `tok/s` benchmarks across nodes are isolated and comparable.

### Compute Node Selection

The `/api/nodes` endpoint returns the available LLM targets:

| Node ID | Label | Role |
|---------|-------|------|
| `auto` | Auto | Tier classifier decides |
| `orin-nano` | Nano (3B) | Fast triage / simple queries |
| `z170n` | 1080 Ti (7B) | Mid-tier general purpose |
| `agx-orin` | AGX Orin (35B) | Heavy reasoning |
| `agx-orin-think` | AGX Think | Strategist / deep analysis |

Selecting a specific node bypasses `classify_tier()` and routes directly to the target `llama-server` endpoint (`ROUTER_URL`, `Z170N_LLM_URL`, or `ORIN_LLM_URL`). Custom endpoints can be added via `EXTRA_LLM_NODES` JSON in `.env`, parsed by `get_extra_llm_nodes()` in `config.py`.

### Strategist Routing

The `_needs_strategist()` function escalates prompts to the 35B model when: the prompt length ≥ 601 characters, contains keywords like `@32b`, `@35b`, `@strategist`, `@think`, or references architectural terms (`architect`, `refactor`, `multi-file`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`). Direct `@14b` or `@tactician` mentions suppress strategist escalation.

### Visual Themes

Each mode drives a distinct CSS theme via `document.body.dataset.mode`:

- **Agent:** Static Gold (`#d4af37`) accent.
- **Brainstorm:** Cyan (`#00f0ff`) + Neon Purple (`#b829ff`) sinusoidal conic-gradient border chaser.
- **Raw:** Emerald (`#10b981`) + Deep Forest Green (`#064e3b`) sinusoidal border chaser.

### Wizards & Profiles

The sidebar exposes **Profile**, **Wizards**, **Projects**, and **Digest** buttons. Wizards are modal-driven workflows (e.g., `provision_pi_netboot.py`) that collect structured parameters — hostname, MAC address, architecture, inventory group — then execute multi-step provisioning (PXE staging, Pi-hole DHCP reservation, Ansible inventory update). Each wizard declares a `WORKFLOW_SPEC` with typed fields, validation rules, and an optional `enable_hardware_detect` flag for auto-detection of plugged-in devices.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/api/chat` | POST | Main chat turn dispatch |
| `/api/nodes` | GET | List available LLM nodes |
| `/api/ui/versions` | GET | Live Git commit metadata |

The `ChatReq` model accepts `message`, `target_node`, `mode`, and `thread_id`. The backend resolves the active LLM via `_get_active_llm()`, which maps node IDs to their respective `llama-server` URLs.

### Turn State Machine

The `harness_fsm.py` module implements a finite state machine via `TurnState` dataclass. Key phases:

1. **Plan** (`_phase_plan`): Evaluates capability gate, resolves pending actions, determines tool routing.
2. **Execute**: Runs matched tools from `REGISTRY`, tracks `tools_ran`, handles consecutive errors.
3. **Commit** (`_commit_turn`): Persists history, appends action receipts, emits telemetry (TPS, context usage, elapsed time).

The `TurnState` tracks `op_mode`, `node_sel`, `gate`, `history`, `active_ctx_limit`, `ctx_used`, `tps`, and `tools_ran` throughout the turn lifecycle.

### Frontend Wiring

- `app.js` manages `localStorage` persistence for node/mode selections.
- `switchWorkspaceTab()` toggles exclusive tab visibility and hides `.dock-wrap` for Machines/Mailbox views.
- The Machines tab uses a pull-down refresh banner (`#machinesPullHint`) with `overscroll-behavior-y: contain` to prevent browser reloads.
- Metrics tab initializes node channels and 1 Hz telemetry on open via `toggleScopePanel()`.
- `ui_version.js` displays the live Git commit hash in `#liveCommitBadge` and houses the UI snapshot rollback selector inside `#settingsMenu`.

### PWA & Mobile

The app ships as a Progressive Web App with `manifest.json`, `apple-mobile-web-app-capable`, and a 192px icon. The sidebar collapses on viewports ≤ 768px via `toggleSidebar()`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **PWA** | Progressive Web App — a web application that installs like a native app via a manifest and service worker |
| **KV** | Key-Value — refers to the KV cache in transformer inference; "four-zone KV prompt prefixes" are structured prompt segments |
| **RAG** | Retrieval-Augmented Generation — injecting external knowledge into prompts before LLM inference |
| **PXE** | Preboot Execution Environment — network booting protocol used to provision bare-metal nodes |
| **TPS** | Tokens Per Second — inference throughput metric |
| **FSM** | Finite State Machine — a computational model with discrete states and transitions |
| **MAC** | Media Access Control — unique hardware address for network interfaces |
| **

---
*Curated by Raphael from Git + RAG on 2026-12-21 03:31 PM EST.*
