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

**Agent (default):** Runs `evaluate_capability_gate()` from `capability_gate.py`, loads the full tool catalog (`REGISTRY` from `tools.py`), applies four-zone KV prompt prefixes via `kv_prompt_bridge.py`, and enforces staging/approval gates (`STAGED_PATCH`, `STAGED_TOOL`). Mutating actions require explicit confirmation — the operator must include a confirmation word (`yes`, `confirm`, `proceed`, `@force`, etc.) before the harness executes. If a mutating tool matches and no confirmation is present, the harness returns a staging prompt listing the matched tools.

**Brainstorm:** Disables `evaluate_capability_gate()` and all cluster tools. The gate is forced to `{"intent": "REASONING", "matched_tools": [], "mutating": False}`. A lightweight conversational system prompt focuses on architecture, trade-offs, and conceptual clarity without unprompted code dumps.

**Raw (Stateless Benchmark):** Clears conversation history (`llm_saved = []`), skips system prompts (`history = []`), and disables KV/RAG preambles so single-turn latency and `tok/s` benchmarks across nodes are isolated.

### Compute Node Routing

The `target_node` parameter selects which LLM endpoint handles inference:

| Node ID | Label | Role |
|---------|-------|------|
| `auto` | Auto | Tier classifier decides |
| `orin-nano` | Nano (3B) | Lightweight triage |
| `z170n` | 1080 Ti (7B) | Mid-tier reasoning |
| `agx-orin` | AGX Orin (35B) | Heavy reasoning |
| `agx-orin-think` | AGX Think | Strategist/deep-think |

Selecting a specific node bypasses `classify_tier()` and routes directly to the target `llama-server` endpoint. The strategist heuristic (`_needs_strategist()`) auto-escalates to the 35B model when the prompt exceeds 600 characters, contains keywords like `architect`, `refactor`, `root cause`, `ansible`, or `playbook`, or when `@32b`, `@35b`, `@strategist`, or `@think` tags are present.

Custom LLM endpoints are supported via `get_extra_llm_nodes()` in `config.py`, which parses `EXTRA_LLM_NODES` JSON from `.env` (supporting custom `id`, `label`, `url`, `model`, `api_key`, and `max_tokens`). These appear dynamically in the `/api/nodes` endpoint and the frontend selector.

### Visual Themes

Each mode drives a distinct color scheme via CSS custom properties bound to `document.body.dataset.mode`:

- **Agent:** Static Gold (`#d4af37`) theme.
- **Brainstorm:** Cyan (`#00f0ff`) + Neon Purple (`#b829ff`) sinusoidal conic-gradient border chaser.
- **Raw:** Emerald (`#10b981`) + Deep Forest Green (`#064e3b`) sinusoidal border chaser.

### Wizards & Profiles

The sidebar exposes **Profile**, **Wizards**, **Projects**, and **Digest** buttons. Wizards are modal-driven workflows (e.g., `provision_pi_netboot.py`) that collect structured parameters — hostname, MAC address, architecture, inventory group — validate them, and execute multi-step provisioning (PXE staging, Pi-hole DHCP reservation, Ansible inventory enrollment). The `WORKFLOW_SPEC` dictionary defines each wizard's fields, categories, and hardware detection flags.

## 3. Deployment & Wiring

### Turn Lifecycle (`harness_fsm.py`)

The `TurnState` dataclass tracks the full lifecycle of a chat turn: `task_id`, `op_mode`, `node_sel`, `gate` evaluation results, `history`, `tools_ran`, `ctx_used`, `tps`, and `reply`. The FSM (Finite State Machine) orchestrates phases — `_phase_plan()` evaluates the gate and pending actions, then dispatches to tool execution or direct LLM inference. `_commit_turn()` finalizes the turn by appending history, computing telemetry metadata (tokens/sec, context usage percentage, tool chain), and returning the payload to the frontend.

### Key API Endpoints

| Endpoint | Purpose |
|----------|---------|
| `POST /chat` | Main chat with `mode` + `target_node` |
| `GET /api/nodes` | Dynamic LLM node list |
| `GET /api/ui/versions` | Live Git commit hash + subject |

### Frontend Wiring

The `index.html` shell loads `raphael.css`, `profiles.css`, and `wizard_modal.css`. The sidebar (`#threadSidebar`) manages multi-thread conversations, background daemon panels, and homelab links. The HUD header displays the Raphael Core orb status, active thread title, and a live commit badge (`#liveCommitBadge`). The `Machines` tab uses a pull-to-refresh banner (`#machinesPullHint`) with `overscroll-behavior-y: contain` to prevent browser reloads on mobile swipe. The `Metrics` tab initializes node channels and 1 Hz telemetry immediately upon opening via `toggleScopePanel()`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **LLM** | Large Language Model — the AI model that generates responses |
| **KV** | Key-Value — refers to the KV cache in transformer inference, or the four-zone prompt prefix system |
| **RAG** | Retrieval-Augmented Generation — injecting external knowledge into prompts |
| **PXE** | Preboot Execution Environment — network booting protocol for provisioning |
| **FSM** | Finite State Machine — a model of computation with discrete states and transitions |
| **MAC** | Media Access Control — unique hardware address for network interfaces |
| **HUD** | Heads-Up Display — the persistent status overlay in the UI header |
| **tok/s** | Tokens per second — inference speed metric |
| **`REGISTRY`** | The Python dictionary of all available tools the agent can invoke |
| **`TurnState`** | Dataclass tracking all state for a single chat turn through the FSM |
| **Capability Gate** | Logic that evaluates whether a request needs tool execution and enforces approval for mutating actions |
| **Strategist** | The 35B model tier auto-selected for complex prompts requiring deep reasoning |
| **`localStorage`** | Browser-side persistent key-value storage used to

---
*Curated by Raphael from Git + RAG on 2026-12-22 11:32 AM EST.*
