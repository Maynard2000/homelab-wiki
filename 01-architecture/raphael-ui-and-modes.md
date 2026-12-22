# Raphael Web Control Plane: Modes (Agent, Brainstorm, Raw) & Wizards

## 1. Purpose & Architecture

The [Raphael](/glossary#raphael) Control Plane is the primary web interface for the homelab AI harness. It decouples **compute node selection** (which [LLM](/06-learning/how-rag-works) handles the request) from **operating behavior** (how the harness processes that request). This separation lets the operator switch between autonomous tool execution, conversational ideation, and stateless benchmarking without reconfiguring infrastructure.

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

**Agent (default):** Runs `evaluate_capability_gate()` from `capability_gate.py`, loads the full tool catalog (`REGISTRY` from `tools.py`), applies four-zone KV prompt prefixes via `kv_prompt_bridge.py`, and enforces staging/approval gates (`STAGED_PATCH`, `STAGED_TOOL`). Mutating tool calls require explicit confirmation — the harness checks for words like `yes`, `confirm`, `proceed`, `execute`, `approved`, or `@force` before allowing destructive actions.

**Brainstorm:** Disables `evaluate_capability_gate()` and all cluster tools. The gate is hard-coded to `{"intent": "REASONING", "matched_tools": [], "mutating": False}`. A lightweight conversational system prompt focuses on architecture, trade-offs, and conceptual clarity without unprompted code dumps.

**Raw (Stateless Benchmark):** Clears conversation history (`llm_saved = []`), skips system prompts (`history = []`), and disables KV/RAG preambles so single-turn latency and `tok/s` benchmarks across nodes are isolated.

### Compute Node Routing

The `/api/nodes` endpoint returns the available LLM targets:

| Node ID | Label | Role |
|---------|-------|------|
| `auto` | Auto | Tier classifier decides |
| `orin-nano` | Nano (3B) | Fast triage / simple queries |
| `z170n` | 1080 Ti (7B) | Mid-tier reasoning |
| `agx-orin` | AGX Orin (35B) | Heavy reasoning |
| `agx-orin-think` | AGX Think | Strategist / deep analysis |

Selecting a specific node bypasses `classify_tier()` and routes directly to the target `llama-server` endpoint (`ROUTER_URL`, `Z170N_LLM_URL`, or `ORIN_LLM_URL`). Custom endpoints can be added via `EXTRA_LLM_NODES` JSON in `.env`, parsed by `get_extra_llm_nodes()` in `config.py`.

### Strategist Routing

The `_needs_strategist()` function escalates prompts to the larger model when: the prompt contains `@32b`, `@35b`, `@strategist`, or `@think`; the prompt length ≥ 601 characters; or trigger keywords like `architect`, `refactor`, `diagnose`, `root cause`, `ansible`, `playbook`, or `systemd` are detected. Inline overrides `@14b` or `@tactician` suppress escalation.

### Visual Themes

Each mode drives a distinct CSS custom-property palette via `document.body.dataset.mode`:

- **Agent:** Static Gold (`#d4af37`)
- **Brainstorm:** Cyan (`#00f0ff`) + Neon Purple (`#b829ff`) sinusoidal conic-gradient border chaser
- **Raw:** Emerald (`#10b981`) + Deep Forest Green (`#064e3b`) sinusoidal border chaser

### Wizards & Profiles

The sidebar exposes **Profile**, **Wizards**, **Projects**, and **Digest** buttons. Wizards are modal-driven guided workflows (e.g., `provision_pi_netboot.py`) that collect structured parameters — hostname, MAC address, architecture, inventory group — validate them, and execute multi-step provisioning (PXE staging, Pi-hole DHCP reservation, Ansible inventory updates). Each wizard defines a `WORKFLOW_SPEC` with typed fields, defaults, and optional hardware auto-detection.

## 3. Deployment & Wiring

### Turn Lifecycle (`harness_fsm.py`)

Every chat request creates a `TurnState` dataclass tracking `task_id`, `thread_id`, `op_mode`, `node_sel`, gate results, history, active model, context usage, and telemetry. The FSM progresses through phases:

1. **`_phase_plan`** — resolves thread history, checks for pending actions, evaluates the capability gate (or hard-codes `REASONING` for brainstorm/raw).
2. **Tool execution** — agent mode runs matched tools from `REGISTRY`, appends action receipts to the reply.
3. **`_commit_turn`** — persists the turn to thread history via `append_history()`, sets pending actions if staging is required, and returns a payload with `done`, `reply`, `meta` (tool trace, tok/s, context usage), and `metrics`.

### Key Endpoints

| Endpoint | Purpose |
|----------|---------|
| `POST /api/chat` | Main chat dispatch (mode + node routing) |
| `GET /api/nodes` | List available LLM nodes |
| `GET /api/ui/versions` | Live Git commit hash + subject |

### Frontend Wiring

The `index.html` shell loads `raphael.css`, `profiles.css`, and `wizard_modal.css`. The HUD header displays a live commit badge (`#liveCommitBadge`) and core state pill. The sidebar (`#threadSidebar`) manages multi-thread conversations, homelab links, daemon panels, and workspace tool launchers. The `Machines` tab uses a pull-to-refresh banner (`#machinesPullHint`) with `overscroll-behavior-y: contain` to prevent browser reloads on swipe. The `Metrics` tab initializes node channels and 1 Hz telemetry immediately upon opening via `toggleScopePanel()`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-Augmented Generation — injecting external knowledge into LLM context before generation |
| **KV** | Key-Value (cache) — stored attention state enabling faster inference on repeated prefixes |
| **PXE** | Preboot Execution Environment — network-booting machines without local storage |
| **FSM** | Finite State Machine — a model of computation with discrete states and transitions |
| **HUD** | Head-Up Display — always-visible status overlay in the UI |
| **MAC** | Media Access Control — unique hardware address for network interfaces |
| **API** | Application Programming Interface — HTTP endpoints for programmatic access |
| **CSS** | Cascading Style Sheets — styling language controlling visual presentation |
| **JSON** | JavaScript Object Notation — lightweight data-interchange format |
| **tok/s** | Tokens per second — inference throughput metric |
| **`REGISTRY`** | The master catalog of all tools the agent can invoke |
| **Capability Gate** | Pre-execution check that classifies intent and blocks unauthorized mutations |

---
*Curated by Raphael from Git + RAG on 2026-12-22 10:17 AM EST.*
