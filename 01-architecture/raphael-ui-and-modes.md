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

**Agent (default):** Runs `evaluate_capability_gate()` from `capability_gate.py`, loads the full tool catalog (`REGISTRY` from `tools.py`), applies four-zone KV prompt prefixes via `kv_prompt_bridge.py`, and enforces staging/approval gates (`STAGED_PATCH`, `STAGED_TOOL`). Mutating tool calls require explicit confirmation words (`yes`, `confirm`, `proceed`, `@force`, etc.) before execution.

**Brainstorm:** Disables `evaluate_capability_gate()` and all cluster tools. Applies a lightweight conversational system prompt focused on architecture, trade-offs, and conceptual clarity without unprompted code dumps. The gate is forced to `{"intent": "REASONING", "matched_tools": [], "mutating": False}`.

**Raw (Stateless Benchmark):** Clears conversation history (`llm_saved = []`), skips system prompts (`history = []`), and disables KV/RAG preambles so single-turn latency and `tok/s` benchmarks across nodes are isolated.

### Compute Node Routing

The `/api/nodes` endpoint returns available LLM targets:

| Node ID | Label | Role |
|---------|-------|------|
| `auto` | Auto | Tier classifier decides |
| `orin-nano` | Nano (3B) | Fast triage / simple queries |
| `z170n` | 1080 Ti (7B) | Mid-tier reasoning |
| `agx-orin` | AGX Orin (35B) | Heavy reasoning |
| `agx-orin-think` | AGX Think | Extended chain-of-thought |

Selecting a specific node bypasses `classify_tier()` triage and routes directly to the target `llama-server` endpoint. The `_needs_strategist()` function auto-escalates to the 35B model when prompts exceed 600 characters, contain trigger keywords (`architect`, `refactor`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`), or include explicit `@32b`/`@35b`/`@strategist`/`@think` tags.

Custom LLM endpoints are supported via `EXTRA_LLM_NODES` JSON in `.env`, parsed by `get_extra_llm_nodes()` in `config.py`. Each entry supports `id`, `label`, `url`, `model`, `api_key`, and `max_tokens`.

### Visual Themes

Each mode drives a distinct CSS theme via `document.body.dataset.mode`:

- **Agent:** Static Gold (`#d4af37`) accent.
- **Brainstorm:** Cyan (`#00f0ff`) + Neon Purple (`#b829ff`) sinusoidal conic-gradient border chaser.
- **Raw:** Emerald (`#10b981`) + Deep Forest Green (`#064e3b`) sinusoidal border chaser.

### Wizards & Profiles

The sidebar exposes **Profile**, **Wizards**, **Projects**, and **Digest** buttons. The Wizard system uses `WORKFLOW_SPEC` dictionaries (e.g., `provision_pi_netboot.py`) defining fields, categories, and a `run(params)` entry point. The Universal Node Netboot Wizard auto-detects hardware, AI-fills naming/IP conventions, reserves Pi-hole DHCP leases, stages PXE OS images, and auto-enrolls nodes upon boot.

## 3. Deployment & Wiring

### FSM Turn Lifecycle

The `harness_fsm.py` module orchestrates each chat turn via a `TurnState` dataclass tracking `task_id`, `op_mode`, `node_sel`, `gate`, `history`, `tools_ran`, `ctx_used`, and `tps`. The `_phase_plan()` function evaluates the capability gate, resolves pending actions, and determines whether to execute tools or return a reasoning-only response. `_commit_turn()` persists history, appends action receipts, and emits telemetry (tokens-per-second, context utilization percentage, elapsed time).

### Key Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/api/nodes` | GET | List available LLM targets |
| `/api/ui/versions` | GET | Live Git commit hash + subject |
| `/api/chat` | POST | Main chat (accepts `mode`, `target_node`) |

### Frontend Assets

- `static/index.html` — PWA shell with manifest, apple-touch-icon, and `viewport-fit=cover`.
- `static/raphael.css` — Core styles, mode themes, workspace tabs.
- `static/wizard_modal.css` — Wizard modal styling.
- `static/profiles.css` — Profile panel styling.
- `static/app.js` — Tab switching, localStorage persistence, node/mode selectors.
- `static/ui_version.js` — Live commit badge (`#liveCommitBadge`) in HUD header.

### Thread Sidebar

The sidebar (`#threadSidebar`) provides multi-thread directive management with `+ New Directive` button, homelab links, background daemon status panel (`#daemonsPanelBox`), and active memory thread list (`#threadList`). On mobile (≤768px), the sidebar auto-closes when opening modals.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FSM** | Finite State Machine — a computational model that processes inputs through defined states and transitions. Here it governs each chat turn's lifecycle. |
| **KV** | Key-Value — refers to the KV cache in transformer models; "KV prompt prefixes" are structured prompt segments that prime the model's cached context. |
| **PWA** | Progressive Web App — a web application that installs like a native app via a manifest and service worker. |
| **PXE** | Preboot Execution Environment — a protocol for booting machines over the network, used here for netboot provisioning. |
| **RAG** | Retrieval-Augmented Generation — a technique that injects relevant documents into the prompt context before generation. |
| **TTL** | Time-To-Live — not directly used here, but relevant to DHCP lease reservations in the netboot wizard. |
| **TLA** | Three-Letter Acronym — the category this section defines. |
| **HUD** | Head-Up Display — the persistent header bar showing core status, commit hash, and navigation tabs. |
| **`REGISTRY`** | The Python dictionary in `tools.py` that maps tool names to their handler functions and metadata. |
| **Capability Gate

---
*Curated by Raphael from Git + RAG on 2026-12-22 12:09 PM EST.*
