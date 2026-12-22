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

**Agent (default):** Runs `evaluate_capability_gate()` from `harness_fsm.py`, loads the full tool catalog (`REGISTRY`), applies four-zone KV prompt prefixes via `kv_prompt_bridge`, and enforces staging/approval gates (`STAGED_PATCH`, `STAGED_TOOL`). Mutating actions require explicit confirmation words (`yes`, `confirm`, `proceed`, `@force`, etc.) before execution.

**Brainstorm:** Disables `evaluate_capability_gate()` and all cluster tools, applying a lightweight conversational system prompt focused on architecture, trade-offs, and conceptual clarity without unprompted code dumps.

**Raw (Stateless Benchmark):** Clears conversation history (`llm_saved = []`), skips system prompts (`history = []`), and disables KV/RAG preambles so single-turn latency and `tok/s` benchmarks across nodes are isolated.

### Compute Node Routing

The `/api/nodes` endpoint returns available LLM targets. Selecting a specific node bypasses `orin-nano` tier triage (`classify_tier()`) and routes directly to the target `llama-server` endpoint.

| Node ID | Label | Role |
|---------|-------|------|
| `auto` | Auto | Tier classifier decides |
| `orin-nano` | Nano (3B) | Fast triage / simple queries |
| `z170n` | 1080 Ti (7B) | Mid-tier reasoning |
| `agx-orin` | AGX Orin (35B) | Heavy reasoning |
| `agx-orin-think` | AGX Think | Strategist / deep analysis |

Custom endpoints are supported via `EXTRA_LLM_NODES` JSON in `.env`, parsed by `get_extra_llm_nodes()` in `config.py`.

### Strategist Routing

The `_needs_strategist()` function escalates prompts to the larger model when: the prompt exceeds 600 characters, contains keywords like `architect`, `refactor`, `diagnose`, `root cause`, `ansible`, `playbook`, or `systemd`, or when explicit tags (`@32b`, `@35b`, `@strategist`, `@think`) are present. Tags `@14b` and `@tactician` suppress escalation.

### Visual Themes

Each mode drives a distinct CSS theme via `document.body.dataset.mode`:

- **Agent:** Static Gold (`#d4af37`)
- **Brainstorm:** Cyan (`#00f0ff`) + Neon Purple (`#b829ff`) conic-gradient border chaser
- **Raw:** Emerald (`#10b981`) + Deep Forest Green (`#064e3b`) border chaser

### Wizards & Profiles

The sidebar exposes **Profile**, **Wizards**, **Projects**, and **Digest** buttons. Wizards are modal-driven workflows (e.g., `provision_pi_netboot.py`) that accept structured fields (hostname, MAC address, architecture, inventory group), validate inputs, and execute multi-step provisioning via SSH to PXE infrastructure.

## 3. Deployment & Wiring

### Ports & Endpoints

The FastAPI app serves the frontend at `/` and exposes key API routes:

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/api/nodes` | GET | List available LLM targets |
| `/api/ui/versions` | GET | Live Git commit hash + subject |
| `/api/chat` | POST | Main chat (mode + node routing) |

### Turn State Machine

`harness_fsm.py` defines `TurnState` — a dataclass tracking `task_id`, `op_mode`, `node_sel`, `gate` results, `tools_ran`, `ctx_used`, `tps`, and `reply`. The `_phase_plan()` function determines whether to invoke tools or pass through to the LLM based on mode and gate intent.

### Frontend Assets

- `static/index.html` — PWA shell with manifest, apple-touch-icon, viewport-fit=cover
- `static/raphael.css` — Core styles, mode themes, workspace tabs
- `static/wizard_modal.css` — Wizard modal styling
- `static/profiles.css` — Profile panel styles
- `static/app.js` — Client logic, localStorage persistence, tab switching
- `static/homelab_links.js` — Sidebar homelab quick-links

### Pull-to-Refresh & Telemetry

The Machines tab uses a touch/click pull-down refresh banner (`#machinesPullHint`) with `overscroll-behavior-y: contain` to prevent browser reloads. The Metrics tab initializes node channels and 1 Hz telemetry immediately upon opening via `toggleScopePanel()`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **PWA** | Progressive Web App — a web application that installs like a native app via a manifest and service worker |
| **KV** | Key-Value — refers to the KV cache in transformer models; "KV prompt bridge" manages prefix caching |
| **RAG** | Retrieval-Augmented Generation — injecting external knowledge into prompts before LLM inference |
| **PXE** | Preboot Execution Environment — network booting protocol used to provision nodes without local media |
| **TTL** | Time-To-Live — not used here, but generally a cache expiry duration |
| **FSM** | Finite State Machine — the turn-state machine in `harness_fsm.py` that tracks each request's lifecycle |
| **CSS** | Cascading Style Sheets — the styling language driving Raphael's visual themes |
| **HUD** | Heads-Up Display — the persistent header bar showing core status, commit hash, and controls |
| **MAC** | Media Access Control — unique hardware address for network interfaces |
| **API** | Application Programming Interface — the HTTP endpoints the frontend calls |
| **tok/s** | Tokens per second — LLM inference throughput metric |
| **ctx** | Context — the token window available to the model (e.g., 8192 tokens) |
| **localStorage** | Browser-side key-value storage that persists across sessions without server involvement |
| **conic-gradient** | A CSS gradient that radiates from a center point, used for animated border effects |
| **tier classifier** | Logic that auto-selects the smallest capable LLM node based on query complexity |

---
*Curated by Raphael from Git + RAG on 2026-12-22 12:22 PM EST.*
