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

**Agent (default):** Runs `evaluate_capability_gate()` to classify intent (`REASONING`, `ACTION_AVAILABLE`, etc.), loads the full tool catalog (`REGISTRY`), applies four-zone KV prompt prefixes via `apply_four_zone_prefix()`, and enforces staging/approval gates (`STAGED_PATCH`, `STAGED_TOOL`). Mutating tool calls require explicit confirmation words (`yes`, `confirm`, `proceed`, `@force`, etc.) before execution. The `TurnState` dataclass in `harness_fsm.py` tracks the full lifecycle: gate result, tools run, context usage, tokens-per-second, and pending actions.

**Brainstorm:** Bypasses `evaluate_capability_gate()` entirely — the gate is hardcoded to `{"intent": "REASONING", "matched_tools": [], "mutating": False}`. All cluster tools are disabled. A lightweight conversational system prompt focuses on architecture, trade-offs, and conceptual clarity without unprompted code dumps.

**Raw (Stateless Benchmark):** Clears conversation history (`llm_saved = []`), skips system prompts (`history = []`), and disables KV/RAG preambles. This isolates single-turn latency and `tok/s` benchmarks across nodes.

### Compute Node Routing

The `target_node` parameter selects which LLM backend handles the request:

| Node ID | Label | Role |
|---------|-------|------|
| `auto` | Auto | Tier classifier decides |
| `orin-nano` | Nano (3B) | Fast triage / lightweight |
| `z170n` | 1080 Ti (7B) | Mid-tier reasoning |
| `agx-orin` | AGX Orin (35B) | Heavy reasoning |
| `agx-orin-think` | AGX Think | Strategist / deep analysis |

Selecting a specific node bypasses `classify_tier()` and routes directly to the target `llama-server` endpoint. The `_needs_strategist()` function auto-escalates to the AGX Think node when prompts exceed 600 characters, contain `@32b`/`@35b`/`@strategist`/`@think` tags, or include trigger words like "architect", "refactor", "diagnose", "root cause", "ansible", "playbook", or "systemd".

Custom LLM endpoints are supported via `get_extra_llm_nodes()` in `config.py`, which parses `EXTRA_LLM_NODES` JSON from `.env` (fields: `id`, `label`, `url`, `model`, `api_key`, `max_tokens`). These appear dynamically in `GET /api/nodes`.

### Visual Themes

Each mode drives a distinct color scheme via CSS custom properties bound to `document.body.dataset.mode`:

- **Agent:** Static Gold (`#d4af37`)
- **Brainstorm:** Cyan (`#00f0ff`) + Neon Purple (`#b829ff`) sinusoidal conic-gradient border chaser
- **Raw:** Emerald (`#10b981`) + Deep Forest Green (`#064e3b`) sinusoidal border chaser

### Wizards & Profiles

The sidebar exposes **Profile**, **Wizards**, **Projects**, and **Digest** buttons. Wizards are modal-driven guided workflows (e.g., `provision_pi_netboot.py`) that collect structured parameters — hostname, MAC address, architecture, inventory group, IP — validate them, and execute multi-step provisioning (PXE staging, Pi-hole DHCP reservation, Ansible inventory updates). Each wizard defines a `WORKFLOW_SPEC` with `id`, `title`, `category`, `fields`, and optional hardware detection.

## 3. Deployment & Wiring

### Ports & Endpoints

The FastAPI app serves the frontend at `/static/` and exposes key API routes:

- `GET /api/nodes` — returns the full node list (built-in + custom from `.env`)
- `GET /api/ui/versions` — returns live Git commit metadata (`head` field: short hash + subject)
- `POST /api/chat` — main chat endpoint accepting `ChatReq` with `target_node`, `mode`, `thread_id`, and message content

### Frontend Structure

The `index.html` loads three stylesheets (`raphael.css`, `profiles.css`, `wizard_modal.css`) and registers as a PWA via `manifest.json` with `apple-mobile-web-app-capable`. The HUD header displays the live commit badge (`#liveCommitBadge`), core status orb (`#coreOrb`), and the active thread title. The sidebar (`#threadSidebar`) contains thread history, daemon status (`#daemonsPanelBox`), and workspace navigation.

### State Management

Thread state is managed server-side via `harness_fsm.py`. The `_commit_turn()` function persists conversation history, appends action receipts for tool runs, and returns telemetry metadata (tokens-per-second, context usage percentage, elapsed time). Pending actions (staged tool calls awaiting confirmation) are stored via `set_pending_action()` and resolved on the next user message if it matches a confirmation word.

The `TurnState` dataclass carries per-request state including `active_ctx_limit` (default 8192), `consecutive_errors` counter, `seen_calls` deduplication set, and `kv_meta` for KV cache telemetry.

### UI Versioning

The `ui_versions.py` module provides snapshot rollback. The UI snapshot selector is accessible inside `#settingsMenu`, and the current commit is always visible in the header pill.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **PWA** | Progressive Web App — a web application that installs like a native app via a manifest and service worker |
| **KV** | Key-Value — refers to the KV cache in transformer models; `kv_prompt_bridge` manages cache-efficient prompt formatting |
| **RAG** | Retrieval-Augmented Generation — injecting external knowledge into prompts before LLM inference |
| **PXE** | Preboot Execution Environment — network booting protocol used to provision nodes without local media |
| **TTL** | Time-To-Live — not directly used here, but relevant to PXE lease durations |
| **HUD** | Heads-Up Display — the persistent header bar showing status, commit info, and navigation |
| **FSM** | Finite State Machine — the `harness_fsm.py` module models turn execution as discrete phases |
| **MAC** | Media Access Control — unique hardware address used for DHCP

---
*Curated by Raphael from Git + RAG on 2026-12-22 05:45 PM EST.*
