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

**Agent mode** (default) runs `evaluate_capability_gate()` on every user message, loads the full tool catalog (`REGISTRY`), applies four-zone KV prompt prefixes via `kv_prompt_bridge`, and enforces staging/approval gates (`STAGED_PATCH`, `STAGED_TOOL`). Mutating tool calls require explicit confirmation words (`yes`, `confirm`, `proceed`, `@force`, etc.) before execution.

**Brainstorm mode** bypasses the capability gate entirely — the gate is hard-coded to `{"intent": "REASONING", "matched_tools": [], "mutating": False}`. All cluster tools are disabled. The system prompt focuses on architecture, trade-offs, and conceptual clarity without unprompted code dumps.

**Raw mode** clears conversation history (`llm_saved = []`), skips system prompts (`history = []`), and disables KV/RAG preambles so single-turn latency and `tok/s` benchmarks across nodes are isolated and comparable.

### Compute Node Selection

The `target_node` parameter routes requests to specific `llama-server` endpoints:

| Node ID | Label | Role |
|---------|-------|------|
| `auto` | Auto | Tier classifier decides |
| `orin-nano` | Nano (3B) | Fast triage / simple queries |
| `z170n` | 1080 Ti (7B) | Mid-tier reasoning |
| `agx-orin` | AGX Orin (35B) | Heavy reasoning |
| `agx-orin-think` | AGX Think | Strategist / deep analysis |

Selecting a specific node bypasses `classify_tier()` and routes directly to the target endpoint (`ROUTER_URL`, `Z170N_LLM_URL`, or `ORIN_LLM_URL`). Custom endpoints are supported via `EXTRA_LLM_NODES` JSON in `.env`, parsed by `get_extra_llm_nodes()` in `config.py`.

### Strategist Routing

The `_needs_strategist()` function escalates prompts to the 35B model when: the prompt contains `@32b`, `@35b`, `@strategist`, or `@think`; the prompt length ≥ 601 characters; or trigger keywords appear (`architect`, `refactor`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`, etc.). Explicit `@14b` or `@tactician` tags suppress escalation.

### Visual Themes

Each mode drives a distinct CSS theme via `document.body.dataset.mode`:

- **Agent:** Static Gold (`#d4af37`)
- **Brainstorm:** Cyan (`#00f0ff`) + Neon Purple (`#b829ff`) conic-gradient border chaser
- **Raw:** Emerald (`#10b981`) + Deep Forest Green (`#064e3b`) border chaser

### Wizards & Side Panel

The sidebar exposes **Profile**, **Wizards**, **Projects**, and **Digest** buttons. The Wizards modal (`wizard_modal.css`) launches structured provisioning workflows. Each wizard is defined by a `WORKFLOW_SPEC` dictionary with fields, validation, and a `run()` function. Example: `provision_pi_netboot.py` automates PXE netboot enrollment — it validates hostnames, checks MAC format, reserves DHCP leases via Pi-hole, stages TFTP boot files, and updates Ansible inventory.

## 3. Deployment & Wiring

### Turn State Machine (`harness_fsm.py`)

The `TurnState` dataclass tracks the full lifecycle of a single request:

- `op_mode`, `node_sel` — mode and target from the request
- `gate` — capability gate result
- `history` — packed context window
- `tools_ran`, `seen_calls` — tool execution tracking
- `active_ctx_limit`, `ctx_used`, `tps` — telemetry

The `_phase_plan()` function branches on `op_mode`: brainstorm/raw skip tool evaluation; agent mode checks for pending actions and confirmation state before proceeding.

### API Endpoints

| Endpoint | Purpose |
|----------|---------|
| `POST /chat` | Main chat (accepts `mode`, `target_node`) |
| `GET /api/nodes` | Lists available LLM nodes |
| `GET /api/ui/versions` | Live git commit metadata |

### Frontend Assets

- `index.html` — PWA shell with manifest, apple-touch-icon, theme-color `#06080c`
- `raphael.css` — Core styles, mode themes, responsive layout
- `wizard_modal.css` — Wizard overlay styling
- `profiles.css` — Profile panel styles
- `app.js` — Tab switching, localStorage persistence, node/mode selectors
- `ui_version.js` — Live commit badge (`#liveCommitBadge`) in HUD header

### Metrics & Telemetry

The Metrics tab initializes node channels and 1 Hz telemetry via `toggleScopePanel()` on open. The `TurnState` records `tps` (tokens per second), `ctx_used` vs `ctx_limit`, and wall-clock duration, surfaced in the response `meta` string.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **PWA** | Progressive Web App — a web app installable to home screen with offline capability |
| **PXE** | Preboot Execution Environment — network boot protocol for provisioning machines without local storage |
| **TFTP** | Trivial File Transfer Protocol — simple file transfer used by PXE for boot images |
| **KV** | Key-Value — refers to the KV cache in transformer inference (stored prompt context) |
| **RAG** | Retrieval-Augmented Generation — augmenting LLM prompts with retrieved documents |
| **TTL** | Time-To-Live — expiration timer on cached or pending items |
| **HUD** | Heads-Up Display — the persistent top bar showing status and controls |
| **CSS** | Cascading Style Sheets — stylesheet language for web page presentation |
| **API** | Application Programming Interface — HTTP endpoints the frontend calls |
| **JSON** | JavaScript Object Notation — lightweight data format for config and messages |
| **MAC** | Media Access Control — unique hardware address for network interfaces |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses on a network |
| **TLD** | Top-Level Domain — not used here; listed for completeness |
| **TLA** | Three-Letter

---
*Curated by Raphael from Git + RAG on 2026-12-22 12:36 AM EST.*
