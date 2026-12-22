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

**Agent (default):** Runs `evaluate_capability_gate()` to classify user intent (`REASONING`, `ACTION_AVAILABLE`, etc.), loads the full tool catalog from `REGISTRY`, applies four-zone KV prompt prefixes via `apply_four_zone_prefix()`, and enforces staging/approval gates (`STAGED_PATCH`, `STAGED_TOOL`). Mutating tool calls require explicit confirmation — the operator must include a confirmation word (`yes`, `confirm`, `proceed`, `@force`, etc.) before execution. The `TurnState` dataclass in `harness_fsm.py` tracks the full lifecycle: gate evaluation, tool execution, context usage, and telemetry.

**Brainstorm:** Disables `evaluate_capability_gate()` and all cluster tools. The gate is forced to `{"intent": "REASONING", "matched_tools": [], "mutating": False}`. A lightweight conversational system prompt focuses on architecture, trade-offs, and conceptual clarity without unprompted code dumps.

**Raw (Stateless Benchmark):** Clears conversation history (`llm_saved = []`), skips system prompts (`history = []`), and disables KV/RAG preambles so single-turn latency and `tok/s` benchmarks across nodes are isolated.

### Compute Node Routing

The `/api/nodes` endpoint returns the available LLM targets:

| Node ID | Label | Role |
|---------|-------|------|
| `auto` | Auto | Tier classifier decides |
| `orin-nano` | Nano (3B) | Fast triage / lightweight |
| `z170n` | 1080 Ti (7B) | Mid-tier reasoning |
| `agx-orin` | AGX Orin (35B) | Heavy reasoning |
| `agx-orin-think` | AGX Think | Strategist / deep analysis |

Selecting a specific node bypasses `classify_tier()` and routes directly to the target `llama-server` endpoint. The `_needs_strategist()` function auto-escalates to the 35B model when the prompt exceeds 600 characters, contains trigger keywords (`architect`, `refactor`, `diagnose`, `ansible`, `playbook`, `systemd`), or includes explicit tags (`@32b`, `@35b`, `@strategist`, `@think`).

Custom LLM endpoints are supported via `get_extra_llm_nodes()` in `config.py`, which parses `EXTRA_LLM_NODES` JSON from `.env` (fields: `id`, `label`, `url`, `model`, `api_key`, `max_tokens`).

### Visual Themes

Each mode drives a distinct CSS theme via `document.body.dataset.mode`:

- **Agent:** Static gold (`#d4af37`).
- **Brainstorm:** Cyan (`#00f0ff`) + neon purple (`#b829ff`) sinusoidal conic-gradient border chaser.
- **Raw:** Emerald (`#10b981`) + deep forest green (`#064e3b`) sinusoidal border chaser.

### Wizards & Profiles

The sidebar exposes **Profile**, **Wizards**, **Projects**, and **Digest** buttons. The Wizard system uses `WORKFLOW_SPEC` dictionaries (e.g., `provision_pi_netboot.py`) that define structured input fields, validation logic, and execution functions. Each wizard declares its `id`, `title`, `category`, `description`, and a `fields` array with name, label, type, options, and required flags. The `run(params)` function handles validation, staging, and execution — for example, the Pi netboot wizard validates MAC addresses, checks hostname uniqueness against `inventory.ini`, reserves DHCP leases via Pi-hole, and stages PXE boot files.

## 3. Deployment & Wiring

### Ports & Endpoints

The FastAPI app serves the frontend at `/static/` and exposes key API routes:

- `GET /api/nodes` — lists available LLM nodes (static + dynamic from `.env`).
- `GET /api/ui/versions` — returns live Git commit metadata (`head` field with hash and subject).
- Chat endpoint accepts `ChatReq` with `target_node`, `mode`, and message payload.

### Frontend Structure

The `index.html` loads `raphael.css`, `profiles.css`, and `wizard_modal.css`. The app shell contains a collapsible thread sidebar (`#threadSidebar`) with sections for workspace tools, background daemons, and active memory threads. The main workspace area holds the HUD header (with `#liveCommitBadge` showing current Git commit), navigation tabs, and the active tab content.

### Key Files

| File | Purpose |
|------|---------|
| `web.py` | FastAPI backend, routing, mode logic |
| `harness_fsm.py` | Turn state machine, gate eval, commit |
| `config.py` | Node definitions, `EXTRA_LLM_NODES` |
| `static/app.js` | Frontend logic, tab switching, API calls |
| `static/raphael.css` | Mode themes, layout, animations |
| `ui_versions.py` | Git commit metadata endpoint |

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **[API](/glossary#api)** — Application Programming Interface; a defined way for software components to communicate.
- **[CSS](/glossary#css)** — Cascading Style Sheets; the language that controls visual styling of web pages.
- **FastAPI** — A modern Python web framework for building APIs, chosen for its async support and speed.
- **KV** — Key-Value; in this context, refers to the KV prompt bridge that structures system context into zones.
- **LLM** — Large Language Model; the AI model (e.g., a 3B or 35B parameter model) that generates responses.
- **[PXE](/glossary#pxe)** — Preboot Execution Environment; a protocol for booting machines over the network, used in the netboot wizard.
- **[RAG](/06-learning/how-rag-works)** — Retrieval-Augmented Generation; a technique that feeds relevant documents to the LLM before generating a response.
- **[REGISTRY](/glossary#registry)** — The Python dictionary of all available tools the agent can invoke during a turn.
- **[TTL](/glossary#ttl)** — Time To Live; not directly used here but relevant to [DHCP](/glossary#dhcp) lease reservations in the netboot wizard.
- **TurnState** — A Python dataclass tracking the full lifecycle of a single conversation turn: gate result, tools run, context usage, and telemetry.
- **UI** — User Interface; the visual frontend the operator interacts with.
- **`localStorage`** —

---
*Curated by Raphael from Git + RAG on 2026-12-22 02:40 PM EST.*
