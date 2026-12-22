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

**Agent (default):** Runs `evaluate_capability_gate()` from `capability_gate.py`, loads the full tool catalog (`REGISTRY` from `tools.py`), applies four-zone KV prompt prefixes via `kv_prompt_bridge.py`, and enforces staging/approval gates (`STAGED_PATCH`, `STAGED_TOOL`). Mutating tool calls require explicit confirmation — the operator must include a confirmation word (`yes`, `confirm`, `proceed`, `@force`, etc.) before execution. The `TurnState` dataclass in `harness_fsm.py` tracks the full lifecycle: gate evaluation, tool execution, context usage, and telemetry.

**Brainstorm:** Disables `evaluate_capability_gate()` and all cluster tools. The gate is hard-set to `{"intent": "REASONING", "matched_tools": [], "mutating": False}`. A lightweight conversational system prompt focuses on architecture, trade-offs, and conceptual clarity without unprompted code dumps.

**Raw (Stateless Benchmark):** Clears conversation history (`llm_saved = []`), skips system prompts (`history = []`), and disables KV/RAG preambles so single-turn latency and `tok/s` benchmarks across nodes are isolated.

### Compute Node Routing

The `/api/nodes` endpoint returns the available LLM targets:

| Node ID | Label | Role |
|---------|-------|------|
| `auto` | Auto | Tier classifier decides |
| `orin-nano` | Nano (3B) | Lightweight triage |
| `z170n` | 1080 Ti (7B) | Mid-tier reasoning |
| `agx-orin` | AGX Orin (35B) | Heavy reasoning |
| `agx-orin-think` | AGX Think | Extended reasoning |

Selecting a specific node bypasses `classify_tier()` and routes directly to the target `llama-server` endpoint. The `_needs_strategist()` function auto-escalates to the 35B model when prompts exceed 600 characters, contain trigger keywords (`architect`, `refactor`, `diagnose`, `ansible`, `playbook`, `systemd`), or include explicit tags (`@32b`, `@35b`, `@strategist`, `@think`).

Custom LLM endpoints are supported via `EXTRA_LLM_NODES` JSON in `.env`, parsed by `get_extra_llm_nodes()` in `config.py`. Each entry supports `id`, `label`, `url`, `model`, `api_key`, and `max_tokens`.

### Visual Themes

Each mode drives a distinct CSS theme via `document.body.dataset.mode`:

- **Agent:** Static Gold (`#d4af37`) accent.
- **Brainstorm:** Cyan (`#00f0ff`) + Neon Purple (`#b829ff`) sinusoidal `@property` conic-gradient border chaser.
- **Raw:** Emerald (`#10b981`) + Deep Forest Green (`#064e3b`) sinusoidal border chaser.

### Wizards & Profiles

The sidebar exposes **Profile**, **Wizards**, **Projects**, and **Digest** buttons. The Wizard system uses `WORKFLOW_SPEC` dictionaries (e.g., `provision_pi_netboot.py`) that define structured forms with typed fields, validation, and a `run(params)` entry point. The Universal Node Netboot Wizard auto-detects hardware, AI-fills naming/IP conventions, reserves Pi-hole DHCP leases, stages PXE OS images, and auto-enrolls upon boot.

## 3. Deployment & Wiring

### Ports & Endpoints

The FastAPI app serves the frontend at `/static/` and exposes API routes including `/api/nodes` (LLM node listing), `/api/ui/versions` (live Git commit metadata), and the main chat endpoint accepting `ChatReq` payloads with `message`, `mode`, `target_node`, and `thread_id` fields.

### Key Files

| File | Purpose |
|------|---------|
| `web.py` | FastAPI backend, mode routing |
| `harness_fsm.py` | Turn state machine, tool execution |
| `capability_gate.py` | Intent classification, tool matching |
| `harness_policy.py` | Staging, confirmation, pending actions |
| `kv_prompt_bridge.py` | Four-zone prefix, telemetry |
| `tools.py` | `REGISTRY`, system prompt builder |
| `config.py` | Node URLs, extra LLM definitions |
| `static/app.js` | Frontend logic, tab switching |
| `static/raphael.css` | Mode themes, layout |

### Persistence

Conversation threads are stored via `append_history()` and resolved through `resolve_thread()`. The `TurnState` dataclass carries `thread_id`, `op_mode`, `node_sel`, `gate`, `history`, `tools_ran`, `ctx_used`, `tps`, and `reply` through the full execution pipeline. Pending actions (staged patches/tools awaiting confirmation) are persisted via `set_pending_action()` and checked on the next turn via `get_pending_action()`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **[API](/glossary#api)** — Application Programming Interface; the HTTP endpoints the frontend calls.
- **[CSS](/glossary#css)** — Cascading Style Sheets; the styling language driving visual themes.
- **[FastAPI](/06-learning/how-rag-works)** — A Python web framework used for the backend server.
- **FSM** — Finite State Machine; the turn lifecycle managed in `harness_fsm.py`.
- **KV** — Key-Value; refers to the KV cache in LLM inference and the prompt bridge system.
- **LLM** — Large Language Model; the AI models served by `llama-server` instances.
- **[PXE](/glossary#pxe)** — Preboot Execution Environment; network booting protocol used by the netboot wizard.
- **[RAG](/06-learning/how-rag-works)** — Retrieval-Augmented Generation; injecting external knowledge into LLM prompts.
- **TTL** — Time To Live; not directly used here but relevant to [DHCP](/glossary#dhcp) lease reservations.
- **TLA** — Three-Letter Acronym; the format of this glossary section.
- **UI** — User Interface; the web frontend rendered in the browser.
- **`REGISTRY`** — The Python dictionary of all available tools the agent can invoke.
- **`TurnState`** — A dataclass tracking one complete interaction turn from gate evaluation through reply.
- **[Capability Gate](/glossary#capability-gate)** — The logic that classifies user intent and determines which tools (if any) are available.
- **St

---
*Curated by Raphael from Git + RAG on 2026-12-22 10:55 AM EST.*
