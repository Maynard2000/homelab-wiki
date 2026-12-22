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

**Agent mode** (default) runs `evaluate_capability_gate()` to classify intent, loads the full tool catalog (`REGISTRY`), applies four-zone KV prompt prefixes, and enforces staging/approval gates (`STAGED_PATCH`, `STAGED_TOOL`). Mutating tool calls require explicit confirmation via keywords (`yes`, `confirm`, `proceed`, `@force`, etc.) before execution.

**Brainstorm mode** bypasses the capability gate entirely, disabling all cluster tools. It applies a lightweight conversational system prompt focused on architecture, trade-offs, and conceptual clarity without unprompted code dumps.

**Raw mode** clears conversation history (`llm_saved = []`), skips system prompts (`history = []`), and disables KV/RAG preambles so single-turn latency and `tok/s` benchmarks across nodes are isolated and reproducible.

### Compute Node Routing

The `/api/nodes` endpoint returns the available LLM targets:

| Node ID | Label | Role |
|---------|-------|------|
| `auto` | Auto | Tier classifier decides |
| `orin-nano` | Nano (3B) | Fast triage / simple queries |
| `z170n` | 1080 Ti (7B) | Mid-tier reasoning |
| `agx-orin` | AGX Orin (35B) | Heavy reasoning |
| `agx-orin-think` | AGX Think | Strategist / deep analysis |

Selecting a specific node bypasses `classify_tier()` and routes directly to the target `llama-server` endpoint. The `_needs_strategist()` function auto-escalates to the 35B model when prompts exceed 600 characters, contain trigger keywords (`architect`, `refactor`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`), or include explicit `@32b`, `@35b`, `@strategist`, or `@think` tags.

Custom LLM endpoints are supported via `EXTRA_LLM_NODES` JSON in `.env`, parsed by `get_extra_llm_nodes()` in `config.py`. Each entry supplies `id`, `label`, `url`, `model`, `api_key`, and `max_tokens`.

### Visual Themes

Each mode drives a distinct CSS theme via `document.body.dataset.mode`:

- **Agent:** Static Gold (`#d4af37`) accent.
- **Brainstorm:** Cyan (`#00f0ff`) + Neon Purple (`#b829ff`) sinusoidal conic-gradient border chaser.
- **Raw:** Emerald (`#10b981`) + Deep Forest Green (`#064e3b`) sinusoidal border chaser.

### Wizards & Profiles

The sidebar exposes **Profile**, **Wizards**, **Projects**, and **Digest** buttons. The Wizard system uses `WORKFLOW_SPEC` dictionaries (e.g., `provision_pi_netboot.py`) that define structured forms with typed fields, validation, and a `run(params)` entry point. The Universal Node Netboot Wizard auto-detects hardware, AI-fills naming/IP conventions, reserves Pi-hole DHCP leases, stages PXE OS images, and auto-enrolls nodes upon boot.

### FSM Turn Lifecycle

The `harness_fsm.py` module implements a finite-state machine via `TurnState` dataclass. Each turn tracks `task_id`, `op_mode`, `node_sel`, `gate` results, `tools_ran`, context usage, and telemetry (`tps`, `ctx_used`). The `_phase_plan()` function resolves pending actions and confirmation state before dispatching to the appropriate LLM node. `_commit_turn()` persists history, appends action receipts, and returns metrics to the frontend.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/api/chat` | POST | Main chat dispatch |
| `/api/nodes` | GET | List LLM targets |
| `/api/ui/versions` | GET | Live git commit metadata |

### Frontend Assets

- `static/index.html` — SPA shell with sidebar, HUD header, workspace tabs, and input dock.
- `static/raphael.css` — Mode-themed custom properties, layout, and animations.
- `static/app.js` — Tab switching, localStorage persistence, API calls.
- `static/profiles.js` / `profiles.css` — Profile modal rendering.
- `static/wizard_modal.css` — Wizard form styling.

### Key Files

| File | Role |
|------|------|
| `web.py` | FastAPI backend, mode/node routing |
| `harness_fsm.py` | Turn state machine, tool dispatch |
| `capability_gate.py` | Intent classification, tool matching |
| `config.py` | Node URLs, extra LLM definitions |
| `harness_policy.py` | Mutating tool lists, confirmation logic |

The `TurnState` dataclass carries `active_ctx_limit` (default 8192 tokens) and `is_fast_chat` flag for tier-triaged short queries. The `pack_history_for_ctx()` function from `history_budget.py` manages context window packing before LLM dispatch.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **SPA** | Single Page Application — a web app that loads once and updates dynamically without full page reloads. |
| **FSM** | Finite State Machine — a computational model that moves through defined states based on inputs and transitions. |
| **KV** | Key-Value — in this context, KV prompt prefixes that structure the system prompt into labeled zones (identity, tools, context, instructions). |
| **RAG** | Retrieval-Augmented Generation — a technique that injects relevant documents into the prompt before LLM generation. |
| **PXE** | Preboot Execution Environment — a protocol for booting machines over the network without a local OS. |
| **TTL** | Time To Live — not used here, but commonly a duration after which data expires. |
| **SPI** | Serial Peripheral Interface — not directly used; included for homelab context awareness. |
| **PWA** | Progressive Web App — indicated by `manifest.json` and apple-mobile-web-app meta tags, enabling install-to-home-screen behavior. |
| **HUD** | Heads-Up Display — the persistent header bar showing core status, commit hash, and navigation. |
| **Capability Gate** | The `

---
*Curated by Raphael from Git + RAG on 2026-12-22 12:03 AM EST.*
