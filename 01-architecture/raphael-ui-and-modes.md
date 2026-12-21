# Raphael Web Control Plane: Modes (Agent, Brainstorm, Raw) & Wizards

## 1. Purpose & Architecture

The Raphael Control Plane is the primary web interface for the homelab AI harness. It decouples **compute node selection** (which [LLM](/06-learning/how-rag-works) handles the request) from **operating behavior** (how the harness processes that request). This separation lets the operator switch between autonomous tool execution, conversational ideation, and stateless benchmarking without reconfiguring infrastructure.

The backend is a FastAPI application (`web.py`) that receives chat requests containing two orthogonal parameters:

- **`target_node`** — routes to a specific `llama-server` endpoint or lets the tier classifier decide.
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

**Agent mode** (default) runs `evaluate_capability_gate()` from `harness_fsm.py`, loads the full tool catalog (`REGISTRY`), applies four-zone KV prompt prefixes via `kv_prompt_bridge`, and enforces staging/approval gates (`STAGED_PATCH`, `STAGED_TOOL`). Mutating tool calls require explicit confirmation words (`yes`, `confirm`, `proceed`, `@force`, etc.) before execution.

**Brainstorm mode** bypasses the capability gate entirely — the gate is hardcoded to `{"intent": "REASONING", "matched_tools": [], "mutating": False}` — and applies a lightweight conversational system prompt focused on architecture, trade-offs, and conceptual clarity without unprompted code dumps.

**Raw mode** clears conversation history (`llm_saved = []`), skips system prompts (`history = []`), and disables KV/RAG preambles so single-turn latency and `tok/s` benchmarks across nodes are isolated and comparable.

### Compute Node Routing

The `/api/nodes` endpoint returns the available LLM targets:

| Node ID | Label | Role |
|---------|-------|------|
| `auto` | Auto | Tier classifier decides |
| `orin-nano` | Nano (3B) | Fast triage / simple queries |
| `z170n` | 1080 Ti (7B) | Mid-tier reasoning |
| `agx-orin` | AGX Orin (35B) | Heavy reasoning |
| `agx-orin-think` | AGX Think | Strategist / deep analysis |

Selecting a specific node bypasses `classify_tier()` triage and routes directly to the target `llama-server` endpoint. The `_needs_strategist()` function auto-escalates to the 35B model when prompts exceed 600 characters, contain trigger keywords (`architect`, `refactor`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`), or include explicit `@32b`/`@35b`/`@strategist`/`@think` tags.

Custom LLM endpoints are supported via `get_extra_llm_nodes()` in `config.py`, which parses `EXTRA_LLM_NODES` JSON from `.env` (supporting custom `id`, `label`, `url`, `model`, `api_key`, and `max_tokens`).

### Visual Themes

Each mode drives a distinct CSS theme via `document.body.dataset.mode`:

- **Agent:** Static Gold (`#d4af37`) accent.
- **Brainstorm:** Cyan (`#00f0ff`) + Neon Purple (`#b829ff`) sinusoidal `@property` conic-gradient border chaser.
- **Raw:** Emerald (`#10b981`) + Deep Forest Green (`#064e3b`) sinusoidal border chaser.

### Wizards & Profiles

The sidebar exposes **Wizards** (`openWizardModal()`) and **Profiles** (`openProfileModal()`) buttons. Wizards are workflow-driven modals backed by `WORKFLOW_SPEC` definitions (e.g., `provision_pi_netboot.py`) that declare fields, validation, and a `run()` entry point. The netboot wizard, for example, auto-detects hardware, AI-fills naming/IP conventions, reserves Pi-hole DHCP leases, stages PXE OS images, and auto-enrolls upon boot.

## 3. Deployment & Wiring

### Backend Entry Point

The FastAPI app in `web.py` exposes:

- `POST /api/chat` — main chat endpoint accepting `ChatReq` with `message`, `mode`, `target_node`, and `thread_id`.
- `GET /api/nodes` — dynamic LLM node list (built-in + custom from `.env`).
- `GET /api/ui/versions` — live Git commit metadata (`head` field from `git log -1 --format=%h · %s`).

### Turn State Machine

`harness_fsm.py` manages the `TurnState` dataclass through phases:

1. **`_phase_plan`** — evaluates the capability gate, resolves pending actions, and determines whether tools should fire.
2. **Tool execution** — iterates matched tools from `REGISTRY`, tracks `tools_ran`, and handles consecutive errors.
3. **`_commit_turn`** — persists history via `append_history()`, sets pending actions for approval flows, and returns the final payload with metrics (`tps`, `ctx_used`, `ctx_limit`).

### Frontend Static Assets

Served from `~/lab-runner/static/`:

- `index.html` — PWA shell with `manifest.json`, apple-touch-icon, and `viewport-fit=cover`.
- `raphael.css` — core styles, mode themes, sidebar, workspace tabs.
- `wizard_modal.css` — wizard overlay styling.
- `profiles.css` — profile management UI.
- `app.js` — control strip logic, tab switching, `localStorage` persistence, pull-to-refresh on Machines tab.

### Key Environment Variables

- `EXTRA_LLM_NODES` — JSON array of custom node definitions.
- `ROUTER_URL`, `Z170N_LLM_URL`, `ORIN_LLM_URL` — endpoint URLs for built-in nodes.
- `PXE_HOST`, `SSH_KEY_PATH`, `SSH_USER` — used by provisioning wizards for PXE operations.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **PWA** | Progressive Web App — a web application that installs like a native app via a manifest and service worker. |
| **PXE** | Preboot Execution Environment — network boot protocol allowing machines to load an OS without local storage. |
| **KV** | Key-Value — refers to the KV cache in transformer models; also used here for prompt prefix zones. |
| **RAG** | Retrieval-Augmented Generation — technique that injects relevant documents into the prompt context. |
| **LLM** | Large Language Model — the AI model (e.g., Llama) that generates responses. |
| **TTL** | Time To Live — not directly used here but relevant to DHCP lease durations in netboot. |
| **`REGISTRY`** | The Python dictionary of all available tools the agent can invoke. |
| **Capability Gate** | The `evaluate_capability_gate()` function that classifies intent and decides which tools to match. |
| **`TurnState`** | A data

---
*Curated by Raphael from Git + RAG on 2026-12-21 02:52 PM EST.*
