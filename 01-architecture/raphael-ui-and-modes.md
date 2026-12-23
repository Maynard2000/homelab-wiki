# Raphael Web Control Plane: Modes (Agent, Brainstorm, Raw) & Wizards

## 1. Purpose & Architecture

The Raphael [Control Plane](/glossary#control-plane) is the primary web interface for the homelab AI harness. It decouples **compute node selection** (which [LLM](/06-learning/how-rag-works) handles the request) from **operating behavior** (how the harness processes that request). This separation lets the operator switch between autonomous tool execution, conversational ideation, and stateless benchmarking without reconfiguring infrastructure.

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

**Agent (default):** Runs `evaluate_capability_gate()` from `capability_gate.py`, loads the full tool catalog (`REGISTRY` from `tools.py`), applies four-zone KV prompt prefixes via `kv_prompt_bridge.py`, and enforces staging/approval gates (`STAGED_PATCH`, `STAGED_TOOL`). Mutating tool calls require explicit confirmation — the user must include a confirmation word (`yes`, `confirm`, `proceed`, `@force`, etc.) before execution proceeds.

**Brainstorm:** Disables `evaluate_capability_gate()` and all cluster tools. The gate is hard-set to `{"intent": "REASONING", "matched_tools": [], "mutating": False}`. A lightweight conversational system prompt focuses on architecture, trade-offs, and conceptual clarity without unprompted code dumps.

**Raw (Stateless Benchmark):** Clears conversation history (`llm_saved = []`), skips system prompts (`history = []`), and disables KV/RAG preambles so single-turn latency and `tok/s` benchmarks across nodes are isolated.

### Compute Node Routing

The `/api/nodes` endpoint returns the available LLM targets:

| Node ID | Label | Role |
|---------|-------|------|
| `auto` | Auto | Tier classifier decides |
| `orin-nano` | Nano (3B) | Fast triage / simple queries |
| `z170n` | 1080 Ti (7B) | Mid-tier general purpose |
| `agx-orin` | AGX Orin (35B) | Heavy reasoning |
| `agx-orin-think` | AGX Think | Extended chain-of-thought |

Selecting a specific node bypasses `classify_tier()` and routes directly to the target `llama-server` endpoint (`ROUTER_URL`, `Z170N_LLM_URL`, or `ORIN_LLM_URL`). Custom endpoints can be added via `EXTRA_LLM_NODES` JSON in `.env`, parsed by `get_extra_llm_nodes()` in `config.py`.

### Strategist Routing

The `_needs_strategist()` function escalates prompts to the larger model when: the prompt contains `@32b`, `@35b`, `@strategist`, or `@think` tags; the prompt exceeds 600 characters; or trigger keywords like `architect`, `refactor`, `diagnose`, `root cause`, `ansible`, `playbook`, or `systemd` are detected.

### Visual Themes

Each mode drives a distinct color scheme via CSS custom properties bound to `document.body.dataset.mode`:

- **Agent:** Static Gold (`#d4af37`)
- **Brainstorm:** Cyan (`#00f0ff`) + Neon Purple (`#b829ff`) conic-gradient border chaser
- **Raw:** Emerald (`#10b981`) + Deep Forest Green (`#064e3b`) border chaser

### Wizards & Profiles

The sidebar exposes **Profile**, **Wizards**, **Projects**, and **Digest** buttons. Wizards are modal-driven workflows (e.g., `provision_pi_netboot.py`) that accept structured fields (hostname, MAC address, architecture, inventory group) and execute multi-step provisioning — PXE staging, Pi-hole DHCP reservation, Ansible inventory updates — with AI-assisted pre-fill.

## 3. Deployment & Wiring

### FSM Turn Lifecycle

The `harness_fsm.py` module orchestrates each chat turn through a `TurnState` dataclass tracking: `task_id`, `thread_id`, `op_mode`, `node_sel`, `gate` evaluation results, `tools_ran`, `ctx_used`, `tps`, and the final `reply`. The `_phase_plan()` function determines whether to invoke tools or respond directly based on mode and gate state.

### Key Ports & Endpoints

| Endpoint | Purpose |
|----------|---------|
| `POST /chat` | Main chat turn (mode + node routing) |
| `GET /api/nodes` | List available LLM targets |
| `GET /api/ui/versions` | Live Git commit metadata |

### Frontend Assets

- `static/index.html` — PWA shell with `manifest.json`, apple-touch-icon, and `viewport-fit=cover`
- `static/raphael.css` — Mode-themed custom properties, workspace tab layout
- `static/wizard_modal.css` — Wizard modal styling
- `static/profiles.css` — Profile panel styling
- `static/app.js` — Tab switching, mode/node persistence, telemetry init

### Metrics Tab

Opening the Metrics tab triggers `toggleScopePanel(true)`, which initializes node channels and begins 1 Hz telemetry polling immediately.

### Machines Tab

The Machines tab uses a pull-down refresh banner (`#machinesPullHint`) with `overscroll-behavior-y: contain` to prevent browser page reloads on mobile swipe.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FSM** | Finite State Machine — a model that processes inputs through defined states and transitions; here it governs each chat turn's lifecycle |
| **KV** | Key-Value — refers to the KV cache in transformer models; "four-zone KV prompt prefixes" are structured prompt segments optimized for cache reuse |
| **PWA** | Progressive Web App — a web application that installs like a native app via a manifest and service worker |
| **PXE** | Preboot Execution Environment — network booting protocol used to provision nodes without local media |
| **RAG** | Retrieval-Augmented Generation — technique that injects relevant documents into the LLM context before generation |
| **TTL** | Time-To-Live — not directly used here, but relevant to cache/prompt lifecycle concepts |
| **`REGISTRY`** | The Python dictionary in `tools.py` that maps tool names to their handler functions and metadata |
| **`TurnState`** | A dataclass in `harness_fsm.py` that accumulates all state for a single chat turn (mode, node, tools run, context usage, reply) |
| **Capability Gate** | A function (`evaluate_capability_gate()`) that inspects the user's message to determine intent (reasoning vs. action) and whether tools should be offered |
| **Staging/Approval** | A safety mechanism in agent mode where mutating tool calls are held pending explicit user confirmation before execution |
| **Tier Classifier** | The `classify_tier()` function that auto-selects the appropriate LLM node

---
*Curated by Raphael from Git + RAG on 2026-12-22 07:37 PM EST.*
