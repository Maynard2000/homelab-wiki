# Raphael Web Control Plane: Modes (Agent, Brainstorm, Raw) & Wizards

## 1. Purpose & Architecture

The [Raphael](/glossary#raphael) Control Plane is the primary web interface for the homelab AI harness. It decouples **compute node selection** (which [LLM](/06-learning/how-rag-works) handles the request) from **operating behavior** (how the harness processes that request). This separation lets the operator switch between autonomous tool execution, conversational ideation, and stateless benchmarking without reconfiguring infrastructure.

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

**Agent mode** (default) runs `evaluate_capability_gate()` from `harness_fsm.py`, loads the full tool catalog (`REGISTRY`), applies four-zone KV prompt prefixes via `kv_prompt_bridge`, and enforces staging/approval gates (`STAGED_PATCH`, `STAGED_TOOL`). Mutating tool calls require explicit confirmation — the user must include a confirmation word (`yes`, `confirm`, `proceed`, `@force`, etc.) before execution proceeds.

**Brainstorm mode** bypasses the capability gate entirely (`gate = {"intent": "REASONING", "matched_tools": [], "mutating": False}`) and applies a lightweight conversational system prompt focused on architecture, trade-offs, and conceptual clarity without unprompted code dumps.

**Raw mode** clears conversation history (`llm_saved = []`), skips system prompts (`history = []`), and disables KV/RAG preambles so single-turn latency and `tok/s` benchmarks across nodes are isolated.

### Compute Node Routing

The `/api/nodes` endpoint returns available LLM targets:

| Node ID | Label | Role |
|---------|-------|------|
| `auto` | Auto | Tier classifier decides |
| `orin-nano` | Nano (3B) | Fast triage / simple queries |
| `z170n` | 1080 Ti (7B) | Mid-tier reasoning |
| `agx-orin` | AGX Orin (35B) | Heavy reasoning |
| `agx-orin-think` | AGX Think | Strategist / deep analysis |

Selecting a specific node bypasses `classify_tier()` and routes directly to the target `llama-server` endpoint. The `_needs_strategist()` function auto-escalates to the 35B model when prompts exceed 600 characters or contain trigger keywords (`architect`, `refactor`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`).

### Visual Themes

Each mode drives a distinct CSS theme via `document.body.dataset.mode`:

- **Agent:** Static Gold (`#d4af37`) accent.
- **Brainstorm:** Cyan (`#00f0ff`) + Neon Purple (`#b829ff`) sinusoidal conic-gradient border chaser.
- **Raw:** Emerald (`#10b981`) + Deep Forest Green (`#064e3b`) border chaser.

### Wizards & Profiles

The sidebar exposes **Profile**, **Wizards**, **Projects**, and **Digest** buttons. Wizards are modal-driven multi-step forms (e.g., `provision_pi_netboot.py`) that collect structured parameters — hostname, MAC address, architecture, inventory group — then execute infrastructure automation (PXE staging, Pi-hole DHCP reservation, Ansible inventory updates). Each wizard declares a `WORKFLOW_SPEC` with typed fields, validation, and a `run()` entrypoint.

## 3. Deployment & Wiring

### Ports & Endpoints

The FastAPI app serves the frontend at `/static/` and exposes:

- `POST /api/chat` — main chat endpoint accepting `ChatReq` (message, `target_node`, `mode`, `thread_id`).
- `GET /api/nodes` — dynamic LLM node list (built-in + `EXTRA_LLM_NODES` from `.env`).
- `GET /api/ui/versions` — live Git commit metadata (`head` field via `git log -1 --format=%h · %s`).

### Turn State Machine

`harness_fsm.py` implements a `TurnState` dataclass tracking `task_id`, `op_mode`, `node_sel`, `gate`, `history`, `tools_ran`, `ctx_used`, and `tps`. The `_phase_plan()` function evaluates the capability gate, checks for pending actions requiring confirmation, and routes accordingly. `_commit_turn()` persists the conversation, appends tool receipts, and emits telemetry metrics.

### Frontend Persistence

- `localStorage.raphael_node` — last selected compute node.
- `localStorage.raphael_mode` — last selected operating mode.
- Thread sidebar (`#threadList`) manages multi-thread conversations with `createNewThread()`.
- `#liveCommitBadge` displays the running Git commit hash in the HUD header.
- `#machinesPullHint` provides touch/click pull-down refresh on the Machines tab with `overscroll-behavior-y: contain` to prevent browser reloads.

### Custom LLM Endpoints

`config.py` exposes `get_extra_llm_nodes()` which parses `EXTRA_LLM_NODES` JSON from `.env`, supporting custom `id`, `label`, `url`, `model`, `api_key`, and `max_tokens` fields. These are merged into the `/api/nodes` response and rendered in the frontend NODE selector.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **KV** | Key-Value — refers to the KV cache in transformer inference; "KV prompt bridge" applies structured prefix zones to the prompt. |
| **RAG** | Retrieval-Augmented Generation — injecting external knowledge into the LLM context before generation. |
| **PXE** | Preboot Execution Environment — network booting protocol used to provision nodes without local media. |
| **MAC** | Media Access Control — unique hardware address for network interfaces, used for DHCP reservations. |
| **HUD** | Heads-Up Display — the persistent header bar showing status, commit info, and controls. |
| **CSS** | Cascading Style Sheets — stylesheet language controlling visual presentation. |
| **API** | Application Programming Interface — HTTP endpoints the frontend calls to interact with the backend. |
| **JSON** | JavaScript Object Notation — lightweight data-interchange format used throughout config and API payloads. |
| **FastAPI** | Python web framework used to serve the control plane backend. |
| **`REGISTRY`** | The Python dictionary of all tools available to the agent in agent mode. |
| **Capability Gate** | The `evaluate_capability_gate()` function that classifies user intent and determines whether tools should be invoked. |
| **Staging/Approval** | Safety mechanism requiring explicit user confirmation before mutating (destructive) tool execution. |
| **Tier Classifier** | `classify_tier()` — auto-selects the smallest capable LLM node when `target_node` is `auto`. |
| **`tok/s`** | Tokens per second — inference throughput metric displayed in telemetry. |
| **Wizard** | A

---
*Curated by Raphael from Git + RAG on 2026-12-21 04:47 PM EST.*
