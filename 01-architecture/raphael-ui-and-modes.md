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

**Agent (default):** Runs `evaluate_capability_gate()` from `harness_fsm.py`, loads the full tool catalog (`REGISTRY`), applies four-zone KV prompt prefixes via `kv_prompt_bridge`, and enforces staging/approval gates (`STAGED_PATCH`, `STAGED_TOOL`). Mutating tool calls require explicit confirmation words (`yes`, `confirm`, `proceed`, `@force`, etc.) before execution.

**Brainstorm:** Bypasses the capability gate entirely — the gate dict is hardcoded to `{"intent": "REASONING", "matched_tools": [], "mutating": False}`. Applies a lightweight conversational system prompt focused on architecture, trade-offs, and conceptual clarity without unprompted code dumps.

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

Selecting a specific node bypasses `classify_tier()` and routes directly to the target `llama-server` endpoint. The `_needs_strategist()` function auto-escalates to the 35B model when prompts exceed 600 characters, contain trigger keywords (`architect`, `refactor`, `playbook`, `systemd`), or include `@32b`/`@35b`/`@strategist`/`@think` tags.

Custom LLM endpoints are supported via `EXTRA_LLM_NODES` JSON in `.env`, parsed by `get_extra_llm_nodes()` in `config.py`.

### Visual Themes

Each mode drives a distinct CSS theme via `document.body.dataset.mode`:

- **Agent:** Static Gold (`#d4af37`).
- **Brainstorm:** Cyan (`#00f0ff`) + Neon Purple (`#b829ff`) sinusoidal conic-gradient border chaser.
- **Raw:** Emerald (`#10b981`) + Deep Forest Green (`#064e3b`) sinusoidal border chaser.

### Wizards & Profiles

The sidebar exposes **Profile**, **Wizards**, **Projects**, and **Digest** buttons. Wizards are modal-driven workflows (e.g., `provision_pi_netboot.py`) that accept structured fields (hostname, MAC, architecture, inventory group), validate inputs, and execute multi-step provisioning — PXE staging, Pi-hole DHCP reservation, Ansible inventory updates — with AI-assisted pre-fill based on a `role_intent` description.

## 3. Deployment & Wiring

### Ports & Endpoints

The FastAPI app serves on the lab-runner host. Key API routes:

| Route | Method | Purpose |
|-------|--------|---------|
| `/api/chat` | POST | Main chat dispatch (mode + node) |
| `/api/nodes` | GET | List available LLM endpoints |
| `/api/ui/versions` | GET | Live git commit metadata |

### Turn Lifecycle (`harness_fsm.py`)

Each request creates a `TurnState` dataclass tracking `task_id`, `op_mode`, `node_sel`, `gate`, `history`, `tools_ran`, `ctx_used`, and `tps`. The `_phase_plan()` function determines routing: brainstorm/raw modes skip the gate; agent mode evaluates `evaluate_capability_gate()` and checks for pending actions requiring confirmation. `_commit_turn()` persists the exchange to thread history, appends an action receipt if tools ran, and returns telemetry (tokens/sec, context usage percentage, elapsed time).

### Frontend Wiring

- `localStorage` keys `raphael_node` and `raphael_mode` persist selections across sessions.
- `switchWorkspaceTab()` toggles exclusive tab visibility and hides/shows the input dock.
- The Machines tab uses a pull-down refresh banner (`#machinesPullHint`) with `overscroll-behavior-y: contain` to prevent browser reloads on swipe.
- The Metrics tab initializes node channels and 1 Hz telemetry immediately upon opening via `toggleScopePanel()`.
- The header displays a live git commit badge (`#liveCommitBadge`) and the UI snapshot rollback selector lives inside `#settingsMenu`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **KV** | Key-Value (cache/prompt); refers to the KV prompt bridge that applies structured prefixes to LLM context |
| **RAG** | Retrieval-Augmented Generation; injecting external knowledge into LLM context |
| **PXE** | Preboot Execution Environment; network booting machines without local storage |
| **PWA** | Progressive Web App; the control plane uses a manifest and service worker for installability |
| **HUD** | Heads-Up Display; the persistent header bar showing status and controls |
| **TTL** | Time-To-Live; not directly used here but relevant to cache/session expiry |
| **API** | Application Programming Interface; the REST endpoints the frontend calls |
| **CSS** | Cascading Style Sheets; drives the per-mode visual theming |
| **JSON** | JavaScript Object Notation; data format for config and API payloads |
| **MAC** | Media Access Control; hardware address used for DHCP reservation |
| **PXE Host** | The server running TFTP/DHCP for network boot provisioning |
| **Capability Gate** | The `evaluate_capability_gate()` function that decides whether a user query requires tool execution and whether it's mutating |
| **TurnState** | A dataclass representing one complete request-response cycle with all telemetry |
| **Four-Zone Prefix** | A structured prompt format applied in agent mode to organize system context into zones |
| **Staging/Approval** | The safety mechanism requiring explicit confirmation before mutating tools execute |
| **Tier Classifier** | The `classify_tier()` function that auto-selects the smallest capable LLM node |
| **Conic-Gradient Chaser**

---
*Curated by Raphael from Git + RAG on 2026-12-22 08:51 PM EST.*
