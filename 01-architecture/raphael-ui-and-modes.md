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

**Agent (default):** Runs `evaluate_capability_gate()` to classify intent, loads the full tool catalog (`REGISTRY`), applies four-zone KV prompt prefixes via `apply_four_zone_prefix()`, and enforces staging/approval gates (`STAGED_PATCH`, `STAGED_TOOL`). Mutating tool calls require explicit confirmation words (`yes`, `confirm`, `proceed`, `@force`, etc.) before execution.

**Brainstorm:** Disables `evaluate_capability_gate()` and all cluster tools. Applies a lightweight conversational system prompt focused on architecture, trade-offs, and conceptual clarity without unprompted code dumps. The gate is forced to `{"intent": "REASONING", "matched_tools": [], "mutating": False}`.

**Raw (Stateless Benchmark):** Clears conversation history (`llm_saved = []`), skips system prompts (`history = []`), and disables KV/RAG preambles so single-turn latency and `tok/s` benchmarks across nodes are isolated.

### Compute Node Routing

The `/api/nodes` endpoint returns the available LLM targets:

| Node ID | Label | Role |
|---------|-------|------|
| `auto` | Auto | Tier classifier decides |
| `orin-nano` | Nano (3B) | Fast triage / simple queries |
| `z170n` | 1080 Ti (7B) | Mid-tier reasoning |
| `agx-orin` | AGX Orin (35B) | Heavy reasoning |
| `agx-orin-think` | AGX Think | Extended chain-of-thought |

Selecting a specific node bypasses `classify_tier()` and routes directly to the target `llama-server` endpoint. The `_needs_strategist()` function auto-escalates to the 35B node when prompts exceed 600 characters, contain trigger keywords (`architect`, `refactor`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`), or include explicit `@32b`/`@35b`/`@strategist`/`@think` tags.

### Visual Themes

Each mode drives a distinct CSS theme via `document.body.dataset.mode`:

- **Agent:** Static Gold (`#d4af37`) accent.
- **Brainstorm:** Cyan (`#00f0ff`) + Neon Purple (`#b829ff`) sinusoidal `@property` conic-gradient border chaser.
- **Raw:** Emerald (`#10b981`) + Deep Forest Green (`#064e3b`) sinusoidal border chaser.

### Wizards & Profiles

The sidebar exposes **Profile**, **Wizards**, **Projects**, and **Digest** buttons. Wizards are modal-driven workflows (e.g., `provision_pi_netboot.py`) that collect structured parameters — hostname, MAC address, architecture, inventory group — validate them, and execute multi-step provisioning (PXE staging, Pi-hole DHCP reservation, Ansible inventory updates). Each wizard declares a `WORKFLOW_SPEC` with fields, categories, and optional hardware detection.

### Finite State Machine (`harness_fsm.py`)

The `TurnState` dataclass tracks per-turn metadata: `task_id`, `op_mode`, `node_sel`, `gate` result, `tools_ran`, `ctx_used`, `tps`, and `reply`. The `_phase_plan()` function reads thread history, resolves pending actions, and determines whether to invoke the capability gate or short-circuit for brainstorm/raw modes. `_commit_turn()` persists the conversation, appends tool receipts, and emits telemetry metrics.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/api/chat` | POST | Main chat dispatch (mode + node) |
| `/api/nodes` | GET | List available LLM targets |
| `/api/ui/versions` | GET | Live Git commit hash + subject |
| `/api/threads` | GET/POST | Thread history CRUD |

The backend reads `ROUTER_URL`, `Z170N_LLM_URL`, and `ORIN_LLM_URL` from environment/config to resolve node endpoints. Custom LLM nodes are defined via `EXTRA_LLM_NODES` JSON in `.env`, parsed by `get_extra_llm_nodes()` in `config.py`.

### Frontend Assets

- `static/index.html` — PWA shell with manifest, apple-touch-icon, and `viewport-fit=cover`.
- `static/raphael.css` — Mode-themed custom properties, `.mode-strip`, `.input-dock` styling.
- `static/app.js` — `switchWorkspaceTab()`, `localStorage` persistence, pull-to-refresh on Machines tab.
- `static/ui_version.js` — Live commit badge (`#liveCommitBadge`) in HUD header.

### Service Management

The FastAPI app runs as a systemd service on the control node. The `Machines` tab uses a touch/click pull-down refresh banner (`#machinesPullHint`) with `overscroll-behavior-y: contain` to prevent browser page reloads on swipe. The `Metrics` tab initializes node channels and 1 Hz telemetry immediately upon opening via `toggleScopePanel()`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **PWA** | Progressive Web App — a web application that installs to the home screen and works offline via a manifest and service worker. |
| **KV** | Key-Value — refers to the KV cache in transformer inference; "four-zone KV prompt prefixes" are structured prompt segments that prime the model for different task types. |
| **RAG** | Retrieval-Augmented Generation — a technique that injects relevant documents into the prompt context before generation. |
| **PXE** | Preboot Execution Environment — a protocol for booting machines over the network, used here for netboot provisioning of new nodes. |
| **FSM** | Finite State Machine — a computational model that tracks discrete states and transitions; here it governs the lifecycle of a single chat turn. |
| **`REGISTRY`** | The Python dictionary of all tools the agent can invoke (SSH, file ops, Ansible, etc.). |
| **`tok/s`** | Tokens per second — the throughput metric for LLM inference speed. |
| **Capability Gate** | A classification step that determines whether a user message requires tool execution (ACTION) or is purely conversational (REASONING). |
| **

---
*Curated by Raphael from Git + RAG on 2026-12-22 08:14 PM EST.*
