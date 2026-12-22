# Raphael Web Control Plane: Modes (Agent, Brainstorm, Raw) & Wizards

## 1. Purpose & Architecture

The [Raphael](/glossary#raphael) [Control Plane](/glossary#control-plane) is the primary web interface for the homelab AI harness. It decouples **compute node selection** (which [LLM](/06-learning/how-rag-works) handles the request) from **operating behavior** (how the harness processes that request). This separation lets the operator switch between autonomous tool execution, conversational ideation, and stateless benchmarking without reconfiguring infrastructure.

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

**Agent (default):** Runs `evaluate_capability_gate()` to classify intent (`REASONING`, `ACTION_AVAILABLE`, etc.), loads the full tool catalog (`REGISTRY`), applies four-zone KV prompt prefixes via `apply_four_zone_prefix()`, and enforces staging/approval gates (`STAGED_PATCH`, `STAGED_TOOL`). Mutating tools require explicit confirmation words (`yes`, `confirm`, `proceed`, `@force`, etc.) before execution.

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
| `agx-orin-think` | AGX Think | Strategist / deep analysis |

Selecting a specific node bypasses `classify_tier()` and routes directly to the target `llama-server` endpoint. The `_needs_strategist()` function auto-escalates to the 35B model when prompts exceed 600 characters, contain trigger keywords (`architect`, `refactor`, `diagnose`, `playbook`, `systemd`), or include explicit `@32b`/`@35b`/`@strategist`/`@think` tags.

### Visual Themes

Each mode drives a distinct CSS theme via `document.body.dataset.mode`:

- **Agent:** Static Gold (`#d4af37`) accent.
- **Brainstorm:** Cyan (`#00f0ff`) + Neon Purple (`#b829ff`) sinusoidal conic-gradient border chaser.
- **Raw:** Emerald (`#10b981`) + Deep Forest Green (`#064e3b`) sinusoidal border chaser.

### Wizards & Profiles

The sidebar exposes **Profile**, **Wizards**, **Projects**, and **Digest** buttons. Wizards are modal-driven workflows (e.g., `provision_pi_netboot`) that collect structured parameters — hostname, MAC address, architecture, inventory group — then execute multi-step automation (PXE staging, Pi-hole DHCP reservation, Ansible inventory updates). Each wizard defines a `WORKFLOW_SPEC` with typed fields, validation, and a `run(params)` entry point.

### Finite State Machine (`harness_fsm.py`)

The `TurnState` dataclass tracks per-turn metadata: `task_id`, `op_mode`, `node_sel`, `gate` classification, `tools_ran`, `ctx_used`, `tps`, and `reply`. The `_phase_plan()` function evaluates the capability gate, checks for pending actions awaiting confirmation, and routes to the appropriate execution path. `_commit_turn()` persists history, appends action receipts, and returns telemetry metrics.

## 3. Deployment & Wiring

### Ports & Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/api/chat` | POST | Main chat (accepts `mode`, `target_node`) |
| `/api/nodes` | GET | List available LLM endpoints |
| `/api/ui/versions` | GET | Live git commit hash + subject |

The `ChatReq` model accepts `target_node` (`auto`, `orin-nano`, `z170n`, `agx-orin`, `agx-orin-think`) and `mode` (`agent`, `brainstorm`, `raw`). Custom LLM endpoints are defined via `EXTRA_LLM_NODES` JSON in `.env`, parsed by `get_extra_llm_nodes()` in `config.py`.

### Frontend Assets

- `static/index.html` — PWA shell with manifest, apple-touch-icon, and viewport-fit=cover.
- `static/raphael.css` — Core styles, mode themes, sidebar, workspace tabs.
- `static/app.js` — Tab switching, localStorage persistence, pull-to-refresh on Machines tab.
- `static/wizard_modal.css` — Wizard modal styling.
- `static/profiles.css` — Profile panel styling.

### Key Integrations

- **Capability Gate** (`capability_gate.py`): Classifies intent and matched tools before execution.
- **Harness Policy** (`harness_policy.py`): Manages `MUTATING_TOOLS`, pending actions, and confirmation logic.
- **History Budget** (`history_budget.py`): Packs conversation history within context limits.
- **KV Prompt Bridge** (`kv_prompt_bridge.py`): Applies four-zone prefixes and records turn telemetry.
- **Tools Registry** (`tools.py`): Full catalog available only in `agent` mode.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **LLM** | Large Language Model — the AI model that generates responses. |
| **PWA** | Progressive Web App — a website installable as a native app on mobile/desktop. |
| **PXE** | Preboot Execution Environment — network booting protocol for provisioning bare-metal nodes. |
| **RAG** | Retrieval-Augmented Generation — injecting external knowledge into LLM context. |
| **KV** | Key-Value (cache) — GPU memory storing attention states for faster inference. |
| **TTL** | Time To Live — how long a cached or reserved entry remains valid. |
| **MAC** | Media Access Control — unique hardware address for network interfaces. |
| **API** | Application Programming Interface — HTTP endpoints the frontend calls. |
| **CSS** | Cascading Style Sheets — styling language controlling visual appearance. |
| **HUD** | Heads-Up Display — the persistent header bar showing status and controls. |
| **FSM** | Finite State Machine — a model that tracks discrete states and

---
*Curated by Raphael from Git + RAG on 2026-12-22 03:54 PM EST.*
