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

**Agent (default):** Runs `evaluate_capability_gate()` to classify intent (`REASONING`, `ACTION_AVAILABLE`, etc.), loads the full tool catalog (`REGISTRY`), applies four-zone KV prompt prefixes via `apply_four_zone_prefix()`, and enforces staging/approval gates (`STAGED_PATCH`, `STAGED_TOOL`). Mutating actions require explicit confirmation words (`yes`, `confirm`, `proceed`, `@force`, etc.) before execution.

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

Selecting a specific node bypasses `classify_tier()` and routes directly to the target `llama-server` endpoint. The `_needs_strategist()` function auto-escalates to the 35B model when prompts exceed 600 characters, contain trigger keywords (`architect`, `refactor`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`), or include explicit `@32b`, `@35b`, `@strategist`, or `@think` tags.

Custom LLM endpoints are supported via `EXTRA_LLM_NODES` JSON in `.env`, parsed by `get_extra_llm_nodes()` in `config.py`. Each entry supports `id`, `label`, `url`, `model`, `api_key`, and `max_tokens`.

### Visual Themes

Each mode drives a distinct CSS theme via `document.body.dataset.mode`:

| Mode | Primary Color | Accent |
|------|---------------|--------|
| Agent | Gold (`#d4af37`) | Static theme |
| Brainstorm | Cyan (`#00f0ff`) | Neon Purple (`#b829ff`) conic-gradient chaser |
| Raw | Emerald (`#10b981`) | Deep Forest (`#064e3b`) chaser |

### Wizards & Profiles

The sidebar exposes **Profile**, **Wizards**, **Projects**, and **Digest** buttons. The Wizard system uses declarative `WORKFLOW_SPEC` dictionaries (e.g., `provision_pi_netboot.py`) that define fields, validation, and a `run(params)` entry point. The Universal Node Netboot Wizard auto-detects hardware, AI-fills naming/IP conventions, reserves Pi-hole DHCP leases, stages PXE OS images, and auto-enrolls upon boot.

## 3. Deployment & Wiring

### Turn Lifecycle (FSM)

The `harness_fsm.py` module implements a finite state machine via `TurnState` dataclass. Each chat turn flows through:

1. **Plan phase** (`_phase_plan`) — resolves thread history, evaluates capability gate, checks for pending actions requiring confirmation.
2. **Execution** — dispatches tools from `REGISTRY`, tracks `tools_ran`, handles consecutive errors.
3. **Commit** (`_commit_turn`) — persists history, appends action receipts, computes telemetry (`tps`, `ctx_used`, `ctx_limit`), and optionally pushes notifications.

### Key Endpoints

| Endpoint | Purpose |
|----------|---------|
| `POST /chat` | Main chat dispatch (mode + node routing) |
| `GET /api/nodes` | Lists available LLM endpoints |
| `GET /api/ui/versions` | Live Git commit hash + subject |

### Frontend Assets

- `static/index.html` — PWA shell with manifest, apple-touch-icon, viewport-fit cover.
- `static/raphael.css` — Core styles, mode themes, workspace tabs.
- `static/app.js` — Tab switching, localStorage persistence, WebSocket/SSE streaming.
- `static/wizard_modal.css` — Wizard modal styling.
- `static/profiles.css` — Profile panel styling.

The sidebar (`#threadSidebar`) provides multi-thread navigation, homelab links, daemon status panels, and a "+ New Directive" button. The HUD header displays the live Git commit badge (`#liveCommitBadge`), core orb status indicator, and the active thread title.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FSM** | Finite State Machine — a computational model that processes inputs through defined states and transitions. |
| **KV** | Key-Value — refers to the KV cache in transformer models; "KV prompt prefixes" are structured prompt zones. |
| **PWA** | Progressive Web App — a web app installable to device home screens with offline capability. |
| **PXE** | Preboot Execution Environment — network booting protocol used to provision nodes without local media. |
| **RAG** | Retrieval-Augmented Generation — technique that injects relevant documents into LLM context. |
| **LLM** | Large Language Model — the AI models (3B–35B parameters) serving inference across nodes. |
| **TTL** | Time-To-Live — not used here, but generally an expiry duration. |
| **HUD** | Heads-Up Display — the persistent header bar showing status and controls. |
| **`REGISTRY`** | The Python dictionary of all available tools the agent can invoke. |
| **Capability Gate** | The `evaluate_capability_gate()` function that classifies user intent and determines whether tools should fire. |
| **Staging/Approval** | Safety mechanism requiring explicit operator confirmation before mutating actions execute. |
| **Tier Classifier** | `classify_tier()` — auto-selects the smallest capable

---
*Curated by Raphael from Git + RAG on 2026-12-22 06:59 PM EST.*
